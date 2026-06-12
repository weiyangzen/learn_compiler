# Research: sources/linux/tools/power/cpupower/utils/cpupower-info.c

## Purpose
This file implements the generic `cpupower info` command. In this version its only active per-CPU information item is Intel performance bias reporting.

## Important APIs/Data Structures
The command entry is `cmd_info`. A bitfield union named `params` tracks requested outputs, currently `perf_bias`. It calls `cpupower_intel_get_perf_bias`, checks `CPUPOWER_CAP_PERF_BIAS`, and uses `sysfs_is_cpu_online` before reading per-CPU values.

## Control Flow
The command rejects POWER architectures, sets locale/textdomain, parses `--perf-bias`, and defaults `params.params` to `0x7` if no option is supplied. Despite that default, the next check returns immediately when `perf_bias` is not set, so no default output is currently produced. If perf-bias is requested, it requires root and CPU capability support, then iterates selected CPUs, defaulting to `base_cpu` when no mask is provided.

## Dependencies
It depends on uname, getopt, cpupower helper state, the x86 perf-bias helper, sysfs online checks, gettext, and global CPU masks from `cpupower.c`.

## Integration Points
`cpupower.c` dispatches `info` as a non-root command, but this file performs a per-feature root check for perf-bias. It shares CPU capability data populated during top-level initialization.

## Risks
The default `params.params = 0x7` is inconsistent with the single declared bitfield and the immediate `if (!params.perf_bias) return ret`, so default behavior is effectively empty. Perf-bias support is Intel-specific but root and capability checks happen after option parsing, so user feedback depends on the requested option. The command exits on read failure rather than returning an error cleanly.

## Test/Build Signals
Build should resolve `cpupower_intel_get_perf_bias`. Runtime tests include `cpupower info --perf-bias` as root and non-root, on Intel systems with and without CPUID perf-bias support, plus non-x86/POWER handling.
