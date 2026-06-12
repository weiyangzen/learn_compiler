# Research: sources/linux/tools/perf/util/trace.h

## Purpose
Declares BPF summary lifecycle hooks for perf trace, with no-op fallbacks when BPF skeleton support is unavailable.

## Important APIs/Data Structures
- Primary symbols visible in this file: trace_summary_mode, trace_prepare_bpf_summary(), trace_start_bpf_summary(), trace_end_bpf_summary(), trace_print_bpf_summary(), trace_cleanup_bpf_summary().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Trace setup prepares a summary mode, starts collection, ends it, prints a bounded summary, then cleans up.

## Dependencies
- Direct includes observed in the file: <stdio.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by perf trace code that optionally summarizes BPF-observed activity.

## Risks
Feature-gated no-ops can make unsupported builds appear successful while producing no summary data.

## Test/Build Signals
- Build with and without HAVE_BPF_SKEL and verify summary output and fallback behavior.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_BPF_SKEL.
