# Research: sources/linux/tools/perf/dlfilters/dlfilter-test-api-v0.c

## Purpose

`dlfilter-test-api-v0.c` is a compatibility test dlfilter for the original perf dlfilter C API. It deliberately embeds the v0 ABI definitions instead of including the current header, then verifies that perf can still call an older filter and provide compatible sample/context helper data.

## Important APIs/Data Structures

- Local copies of v0 `PERF_DLFILTER_FLAG_*`, `struct perf_dlfilter_sample`, `struct perf_dlfilter_al`, and `struct perf_dlfilter_fns`.
- Global `struct perf_dlfilter_fns perf_dlfilter_fns` is populated by perf's dlfilter loader.
- `struct filter_data` stores expected instruction pointer, address, early-filter mode, and callback counters.
- Exported callbacks are `start()`, `filter_event_early()`, `filter_event()`, `stop()`, and `filter_description()`.
- Check helpers validate sample fields, address resolution, event attributes, and object-code reads.

## Control Flow

`start()` allocates `filter_data`, verifies the six expected `--dlarg` values, and records expected `ip`, `addr`, and early-filter behavior. `filter_event_early()` and `filter_event()` both call `do_checks()`, which enforces callback order, validates the sample against fixed expected values, checks the perf event attribute, and conditionally exercises `resolve_ip()`, `resolve_addr()`, `resolve_address()`, and `object_code()`. `filter_event_early()` can return a filtering decision based on `do_early`; `filter_event()` returns 1 to filter the event after checks. `stop()` verifies it is called once with the same data pointer and frees state.

## Dependencies

- Uses the perf dlfilter ABI as implemented by the loader, but intentionally avoids `perf/perf_dlfilter.h`.
- Depends on Linux `perf_event.h` and `types.h` for ABI types.
- The corresponding perf test must provide the expected dlarg values and synthetic or controlled sample fields.

## Integration Points

- Used by the perf dlfilter C API test suite to catch ABI regressions.
- Exercises the loader-populated `perf_dlfilter_fns` table and the filter lifecycle.
- Validates that newer perf remains compatible with v0 structures that are smaller than the current API.

## Risks

- The expected sample values are hard-coded, so the test harness must stay synchronized.
- `start()` calls `test_fail()` on allocation failure but does not immediately return after a NULL allocation, making the test rely on normal allocation success.
- Because this file copies ABI definitions, any intentional compatibility update must be reflected here manually.

## Test/Build Signals

- A passing test reaches `stop()` with one early callback and, depending on mode, one normal callback.
- Failures return negative values and optionally print debug messages when `verbose` is enabled through dlarg.
- Build failures indicate type drift in copied dependencies or loader expectations.
