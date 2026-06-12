# Research: sources/linux/tools/power/cpupower/utils/helpers/msr.c

## Purpose
This x86-only helper implements direct model-specific register access for cpupower. It reads and writes `/dev/cpu/<cpu>/msr` and exposes an Intel turbo ratio MSR accessor.

## Important APIs/Data Structures
Public APIs are `read_msr`, `write_msr`, and `msr_intel_get_turbo_ratio`. Important MSR constants include `MSR_IA32_PERF_STATUS`, `MSR_IA32_MISC_ENABLES`, and `MSR_NEHALEM_TURBO_RATIO_LIMIT`, though only the turbo ratio constant is used here.

## Control Flow
`read_msr` and `write_msr` construct a device path, open it read-only or write-only, seek to the requested MSR index, perform a full-width 64-bit read/write, close the file, and return 0 or -1. `msr_intel_get_turbo_ratio` first checks `CPUPOWER_CAP_HAS_TURBO_RATIO`, then reads `MSR_NEHALEM_TURBO_RATIO_LIMIT`.

## Dependencies
It is compiled only on i386/x86_64. It depends on `/dev/cpu/*/msr`, the kernel msr module, file-descriptor APIs, and global `cpupower_cpu_info` capability flags.

## Integration Points
`cpupower.c` attempts to load `msr` for root users on x86_64. Frequency-info, AMD helper decoding, and idle monitors use these MSR primitives for boost, pstate, APERF/MPERF, TSC, and C-state residency reads.

## Risks
Access requires root and a loaded/supported msr device. `lseek` uses `SEEK_CUR` after opening a new fd, equivalent to `SEEK_SET` at offset zero but less explicit. Errors collapse to -1 without preserving detailed errno for callers. Direct MSR writes can be dangerous if used with incorrect indices, though this file itself writes only caller-provided values.

## Test/Build Signals
Build should exclude this file on non-x86 or compile guarded code correctly. Runtime smoke tests are root-only: read TSC or known read-only MSRs, fail gracefully when `/dev/cpu/<cpu>/msr` is missing, and verify turbo ratio reporting on supported Intel systems.
