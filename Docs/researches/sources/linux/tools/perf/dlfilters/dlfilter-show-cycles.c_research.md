# Research: sources/linux/tools/perf/dlfilters/dlfilter-show-cycles.c

## Purpose

`dlfilter-show-cycles.c` is a perf script dlfilter shared-object source that prepends cumulative and delta cycle counts to each printed sample line. It groups counts by CPU when CPU is present, otherwise by thread id.

## Important APIs/Data Structures

- Includes the current `perf/perf_dlfilter.h` API.
- `filter_event_early()` accumulates `sample->cyc_cnt` before normal filtering.
- `filter_event()` prints the current total and delta for the sample's event class.
- `filter_description()` exposes short and long descriptions to perf.
- `cycles[MAX_CPU][MAX_ENTRY]` and `cycles_rpt[MAX_CPU][MAX_ENTRY]` track per-CPU totals and last-reported values.
- `table[TABLESZ]` is a simple open-addressed thread table storing per-TID totals when CPU is unavailable.
- Event classes are `INSTR_CYC`, `BRNCH_CYC`, and `OTHER_CYC`.

## Control Flow

For each sample, `filter_event_early()` ignores samples without `cyc_cnt`, classifies the event name with `event_entry()`, and adds the count to either the per-CPU array or the per-thread hash table. Later, `filter_event()` classifies the event again, finds the matching CPU or TID storage, prints the total and difference from the last report, and updates the report baseline. If no CPU or TID can be used, it prints blank padding.

## Dependencies

- Requires perf dlfilter loader support and a sample stream that populates `cyc_cnt`, normally from IPC-related sample data.
- Depends on `sample->event`, `sample->cpu`, `sample->tid`, and `sample->cyc_cnt` from `struct perf_dlfilter_sample`.
- Uses stdio/string only beyond the dlfilter API.

## Integration Points

- Loaded by perf through `--dlfilter`.
- `filter_event_early()` runs before perf's internal filtering, so cycle totals can include events before later line-print filtering.
- Output formatting is designed to prefix perf script output without suppressing events; both filter callbacks return 0.

## Risks

- `MAX_CPU` is fixed at 4096; higher CPU ids fall back to TID only when TID is valid.
- The TID table stops at half full and emits `Too many threads`, after which counts for new TIDs are unavailable.
- Event classification uses prefix string checks for `instructions` and `branches`; other aliases fall into `OTHER_CYC`.
- Static global state means a dlfilter instance is not reentrant and assumes perf calls it serially.

## Test/Build Signals

- Build as a dlfilter shared object and load with `perf script --dlfilter`.
- Expected output adds two 10-character numeric columns: cumulative cycles and delta cycles.
- Samples without cycle counts produce no accumulation.
- Stress with many threads or high CPU ids validates fallback and error behavior.
