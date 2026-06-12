# Research: sources/llvm-project/.ci/metrics/metrics.py

## Purpose

This long-running script scrapes selected LLVM GitHub Actions workflow/job metrics and uploads them to Grafana in Influx line protocol. It tracks premerge queue size, running job counts, completed job queue/run times, success status, libc++ stage aggregates, heartbeat, and scrape-depth age.

## Important APIs/Data Structures

Key dataclasses are `JobMetrics`, `GaugeMetric`, and `AggregateMetric`. Configuration constants include `GRAFANA_URL`, `SCRAPE_INTERVAL_SECONDS`, `GITHUB_WORKFLOW_TO_TRACK`, `GITHUB_JOB_TO_TRACK`, `GITHUB_WORKFLOWS_MAX_PROCESS_COUNT`, `GITHUB_WORKFLOW_MAX_CREATED_AGE_HOURS`, and `GRAFANA_METRIC_MAX_AGE_MN`. Important functions are `_construct_aggregate`, `create_and_append_libcxx_aggregates`, `clean_up_libcxx_job_name`, `github_get_metrics`, `upload_metrics`, and `main`.

## Control Flow

`main()` reads GitHub and Grafana credentials, then loops forever every five minutes. Each iteration creates a PyGithub client, gets the `llvm/llvm-project` repository, scrapes recent workflow runs, uploads generated metrics, and remembers workflow IDs already seen completed. `github_get_metrics` walks recent workflow runs without API filters, skips old or already-completed runs, tracks queued/running counts for active jobs, converts completed jobs to `JobMetrics`, appends libc++ stage aggregates, and emits heartbeat/depth gauges.

## Dependencies

The script depends on `PyGithub`, `requests`, and standard `collections`, `datetime`, `logging`, `os`, `time`, and `dataclasses`. Required environment variables are `GITHUB_TOKEN`, `GRAFANA_API_KEY`, and `GRAFANA_METRICS_USERID`. It depends on GitHub workflow/job names matching configured strings.

## Integration Points

Metrics are uploaded to Grafana Cloud using HTTP POST to `GRAFANA_URL`. GitHub workflow names map to stable Grafana metric prefixes, and job names map to metric suffixes. The libc++ workflow is treated specially: macOS/Windows jobs are ignored, job names are normalized, and stage aggregate metrics are synthesized.

## Risks

The GitHub API pagination/filtering workaround scans a bounded number and age of runs, so long-tail jobs or unusually high workflow volume can be missed. Metric timestamps older than Grafana's accepted age are dropped. `ag_name` is conditionally assigned in the libc++ active-job path and depends on job names containing stage markers. Time deltas use `timedelta.seconds`, which drops days and can obscure very long durations.

## Test/Build Signals

`metrics_test.py` covers upload formatting for gauge/job/aggregate metrics, bad response handling, unsupported metric objects, libc++ aggregate creation across stages/workflows, mixed job lists, and libc++ job-name cleanup. Operational signals are accepted Grafana writes, heartbeat metrics, queue/running gauges, and logs about dropped stale jobs or inconsistent timestamps.
