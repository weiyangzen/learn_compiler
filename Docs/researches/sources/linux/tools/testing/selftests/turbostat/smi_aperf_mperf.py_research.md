# Research: sources/linux/tools/testing/selftests/turbostat/smi_aperf_mperf.py

## Purpose
This Python selftest verifies turbostat columns that depend on SMI, APERF, MPERF, and optionally IPC counters across MSR-backed and perf-backed counter-source modes.

## Important APIs and Data Structures
Important constants are `MSR_IA32_MPERF`, `MSR_IA32_APERF`, `EXPECTED_COLUMNS_DEBUG_DEFAULT`, and `SMI_APERF_MPERF_DEPENDENT_BICS`. Helpers `check_perf_access()` and `check_msr_access()` decide whether to test default, `--no-perf`, and `--no-msr` modes.

## Control Flow
The script detects a base CPU, probes perf events `msr/mperf/`, `msr/aperf/`, and `msr/smi/`, probes `/dev/cpu/<cpu>/msr`, selects supported counter-source options, then for each dependent BIC runs turbostat normally and with `--debug`, comparing the first header line to expected columns.

## Dependencies
It depends on Python, `ctypes` for `sched_getcpu()` when available, `perf`, `turbostat`, `timeout`, `/dev/cpu/*/msr` access, and platform support for MSR/perf counters.

## Integration Points
It belongs to turbostat selftests and validates that counter-source selection does not break key APERF/MPERF/SMI-derived output columns.

## Risks
Coverage is hardware and permission dependent. Missing both MSR and perf access skips the whole test. Exact header comparison can fail on output format changes. The fallback base CPU 0 assumes CPU0 is online.

## Test/Build Signals
Success prints `OK` for each tested BIC/source/mode combination. Missing both access paths exits 0 with SKIP; missing binaries, turbostat failures, or mismatched headers exit 1.
