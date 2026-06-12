# Research: sources/llvm-project/.ci/metrics/metrics_test.py

## Purpose

This unittest module verifies the local, non-network behavior of `metrics.py`: Influx line protocol formatting, Grafana upload call shape, aggregate metric construction, error handling, and libc++ job-name normalization.

## Important APIs/Data Structures

Tests instantiate `metrics.GaugeMetric`, `metrics.JobMetrics`, and `metrics.AggregateMetric`. They patch `requests.post` with `unittest.mock` and use a local `FakeMetric` dataclass for unsupported-object testing. Aggregate tests inspect appended `AggregateMetric` objects and their queue time, run time, status, completion timestamp, and workflow ID.

## Control Flow

Upload tests call `metrics.upload_metrics(...)` and inspect `requests.post` arguments. Aggregate tests build job lists representing one stage, multiple workflow IDs, all three stages, mixed non-libc++ jobs, or no libc++ jobs, then call `create_and_append_libcxx_aggregates`. The final test calls `clean_up_libcxx_job_name` for expected and bad libc++ job-name shapes.

## Dependencies

The module depends on `unittest`, `unittest.mock`, `dataclasses.dataclass`, `requests.Response`, and the adjacent `metrics` module. It does not call GitHub or Grafana because HTTP posting is mocked and GitHub scraping is not covered.

## Integration Points

These tests protect the Grafana ingestion contract: metric names are lowercased/space-normalized, gauge metrics use `value=`, job metrics use `queue_time`, `run_time`, and `status`, and aggregate metrics use the aggregate fields. They also protect the semantic contract for libc++ stage aggregation.

## Risks

The suite does not exercise `github_get_metrics` against mocked GitHub workflow/job objects, so pagination, queued/running counters, stale filtering, and active workflow handling have less direct coverage. Exact numeric aggregate expectations are strong but tied to nanosecond fixture values and the current aggregate algorithm.

## Test/Build Signals

Run with `python -m unittest metrics_test.py` from `.ci/metrics` or with an equivalent import path. Passing tests indicate local formatting and aggregation behavior remains stable before deploying the metrics container/script.
