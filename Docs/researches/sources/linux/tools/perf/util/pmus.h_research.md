# Research: sources/linux/tools/perf/util/pmus.h

## Purpose
`pmus.h` declares the global PMU registry API that locates, scans, prints, and tears down loaded PMUs.

## Important APIs/Data Structures
- `pmu_name_len_no_suffix()` and `pmu_name_cmp()` expose PMU-name suffix handling, with comparison exported for tests.
- Lookup APIs include `perf_pmus__find()`, `perf_pmus__find_by_type()`, and `perf_pmus__find_by_attr()`.
- Scan APIs cover all PMUs, core PMUs, event-driven scan narrowing, and wildcard matching.
- Print APIs emit PMU events and raw PMU descriptors through `struct print_callbacks`.
- Test helpers add synthetic PMUs and expose a fake PMU.

## Control Flow
Callers obtain PMUs by name, type, attr, or scan cursor. The implementation lazily populates internal lists as required, so the header abstracts away when sysfs and tool PMUs are read.

## Dependencies
- Forward declarations of `struct perf_pmu`, `struct perf_event_attr`, and `struct print_callbacks`.
- Implementation depends on `pmu.h`, but this header avoids exposing that full dependency to every caller.

## Integration Points
- Used by event parsing, event listing, attr formatting, libpfm support, evsel PMU resolution, and PMU tests.
- Provides a central lifecycle hook through `perf_pmus__destroy()`.

## Risks
- Scan APIs rely on cursor-style iteration; callers must not free or mutate registry lists while scanning.
- Lazy global state can surprise callers that expect a fresh view of sysfs after PMU changes.
- Test-only helpers are public enough to be misused outside tests.

## Test/Build Signals
- Header compatibility is exercised by most perf util code.
- Tests should validate lookup by attr/type, scan behavior on core/non-core PMUs, and teardown/reload behavior.
