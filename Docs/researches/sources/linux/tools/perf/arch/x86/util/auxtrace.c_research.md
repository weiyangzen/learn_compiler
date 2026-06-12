# Research: sources/linux/tools/perf/arch/x86/util/auxtrace.c

## Purpose

`auxtrace.c` selects the x86 AUX trace recording backend for a perf `evlist`. It detects Intel CPUs, checks whether the event list contains Intel PT or Intel BTS PMU events, rejects using both at the same time, and returns the corresponding `struct auxtrace_record` implementation.

## Important APIs and Data Structures

The public function is `auxtrace_record__init(struct evlist *evlist, int *err)`. It obtains a CPUID string for the minimum CPU in `evlist->core.all_cpus`, checks for the `GenuineIntel,` vendor prefix, and delegates to the Intel-specific helper.

The file-local helper `auxtrace_record__init_intel()` uses `perf_pmus__find()`, walks `evlist` entries, and returns `intel_pt_recording_init(err)` or `intel_bts_recording_init(err)`.

Important data structures are `struct evlist`, `struct evsel`, `struct perf_pmu`, `struct auxtrace_record`, and `struct perf_cpu`.

## Control Flow

`auxtrace_record__init()` initializes `*err` to zero, reads CPUID, and exits with an error if CPUID retrieval fails. Non-Intel CPUs return `NULL` with no error.

On Intel CPUs, `auxtrace_record__init_intel()` looks up the Intel PT and BTS PMUs, scans the event list for matching PMU types, rejects a mixed PT+BTS list with `-EINVAL`, and otherwise initializes the single detected backend. If neither trace PMU is present, it returns `NULL`.

## Dependencies

The file depends on perf PMU discovery, evlist iteration, CPUID retrieval, Intel PT/BTS recording initialization, debug/error output, and AUX trace abstractions.

It assumes PMU type numbers in `evsel->core.attr.type` can be compared directly with discovered `perf_pmu->type` values.

## Integration Points

This function is the arch-specific implementation behind generic AUX trace recording setup. It integrates perf event selection with Intel PT and Intel BTS recorder constructors while keeping the vendor check local to x86.

The selected `auxtrace_record` object is returned to higher-level perf record code, which then uses backend-specific methods for AUX buffer configuration and trace data handling.

## Risks

If CPUID lookup fails for the selected minimum CPU, AUX trace setup fails even if other CPUs might work. A missing PMU discovery result means matching events are not detected. Hybrid or unusual PMU layouts could expose type-matching assumptions.

The PT and BTS mutual-exclusion check is simple and strict. It prevents ambiguous simultaneous recording but also means any future valid mixed mode would require explicit changes here.

## Test/Build Signals

Build success confirms the x86 arch implementation matches generic AUX trace interfaces. Runtime signals include successful recorder creation for Intel PT or BTS event lists, `-EINVAL` and an error message for mixed PT/BTS use, and `NULL` with no error for non-Intel or non-AUX event lists.
