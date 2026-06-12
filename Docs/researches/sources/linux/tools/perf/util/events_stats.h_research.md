# Research: sources/linux/tools/perf/util/events_stats.h

## Purpose

`events_stats.h` defines counters used to summarize perf event stream health and histogram sample totals, especially lost events, lost samples, dropped BPF samples, AUX issues, invalid callchains, and aggregate periods/latencies.

## Important APIs and Data Structures

- `struct events_stats` stores total lost event/sample counts, AUX loss/partial/collision totals, invalid-chain totals, per-record-type event counts, unknown IDs/events, unprocessable samples, auxtrace error counts, and `/proc` map timeout counts.
- `struct hists_stats` stores histogram totals for period, non-filtered period, latency, non-filtered latency, sample counts, lost samples, and dropped samples.
- `events_stats__inc()` increments per-record-type counters.
- `events_stats__fprintf()` prints the collected statistics.

## Control Flow

Event processing code increments counters as records are decoded and as errors/loss conditions are encountered. Reporting code later prints the aggregate state. Lost sample comments distinguish kernel lost samples from BPF-filter-dropped samples by the `PERF_RECORD_MISC_LOST_SAMPLES_BPF` misc flag.

## Dependencies

The header depends on `stdio.h`, `perf/event.h`, Linux integer types, and `auxtrace.h` for `PERF_AUXTRACE_ERROR_MAX`.

## Integration Points

`struct evlist` embeds `struct events_stats`, and histogram/reporting code uses `struct hists_stats`. Session processing and auxtrace handling update these counters to inform final warnings and summaries.

## Risks

The distinction between number of loss records and total lost payload counts is easy to confuse. BPF dropped samples share the LOST_SAMPLES record type and require misc-flag interpretation. Array sizes rely on `PERF_RECORD_HEADER_MAX` and `PERF_AUXTRACE_ERROR_MAX` matching all possible indices.

## Test and Build Signals

Tests should verify event type increments, lost versus dropped sample accounting, AUX error indexing, and printed summaries after synthetic streams containing unknown events, lost events, BPF drops, and invalid callchains.
