# Listen Count Dashboard

The Listen Count Dashboard shows how listening counts for artists and album releases change across saved ListenBrainz snapshots. Visitors can filter by snapshot date, explore charts and data tables, read an AI-generated summary, and ask questions about the listening data.

## Public dashboard

https://f26-day2-team-4project-lmbvcmzq4ax9mjaujns7wd.streamlit.app/

The dashboard is deployed on Streamlit Community Cloud and runs from the repository’s `main` branch. After a change is merged to `main`, Streamlit Community Cloud deploys the updated app.

If the app has had no visitors for 12 hours, Streamlit Community Cloud may put it to sleep. If you see a sleep screen, select **“Yes, get this app back up!”** and wait for it to load.

## Data and refresh

The project uses the ListenBrainz API to collect listening-count snapshots for artists and album releases. The dated snapshot files saved in `data/` are the source data.

The GitHub Actions refresh workflow runs every other day and can also be started manually. It fetches new data and runs `src/summarize.py` to generate `data/summary.md` from the available listening data. The dashboard displays the summary and the date range it covers.

If summary generation fails, the workflow can still commit the new snapshot, and the previous summary remains in place.

The summary and database are derived from the saved snapshots. `project.db` is rebuilt from those snapshots and is not committed to the repository. The generated summary file is committed by the refresh workflow.

The chat uses Groq to answer questions about the listening data shown in the dashboard. It should say when the available data cannot answer a question.

## Run the dashboard locally

You need Python 3.12 or a compatible Python version.

Install the packages listed in `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

Rebuild the database from the saved snapshots:

```bash
python src/build_db.py
```

Start the dashboard:

```bash
streamlit run src/app.py
```

## Chart details

Album releases are identified by their release MBID. The album chart uses a short part of the MBID in each label so releases with the same album and artist names can appear as separate lines.

## Required secret names

Secret values belong in the appropriate GitHub or Streamlit settings. 

- GitHub Actions repository secret: `GROQ_API_KEY`
- GitHub Actions organization secret: `REFRESH_TOKEN1`
- Streamlit Community Cloud app secret: `GROQ_API_KEY`

## Project files

- `src/app.py` runs the Streamlit dashboard.
- `src/fetch.py` retrieves new ListenBrainz snapshots.
- `src/build_db.py` builds the database from saved snapshots.
- `src/summarize.py` generates the listening summary.
- `data/` contains saved snapshots and the generated summary.
- `requirements.txt` lists the Python packages needed by the project.
- `.github/workflows/refresh.yml` defines the scheduled and manual refresh workflow.
