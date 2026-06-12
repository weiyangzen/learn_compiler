# Research: sources/linux/tools/power/cpupower/utils/cpupower-set.c

## Purpose
This file implements the generic `cpupower set` command for non-cpufreq-specific tuning: Intel performance bias, energy performance preference, AMD pstate mode, and turbo/boost toggling.

## Important APIs/Data Structures
The command entry is `cmd_set`. It uses a bitfield union to track `perf_bias`, `epp`, `mode`, and `turbo_boost` parameters. It calls `cpupower_intel_set_perf_bias`, `cpupower_set_epp`, `cpupower_set_amd_pstate_mode`, `cpupower_set_intel_turbo_boost`, `cpupower_set_generic_turbo_boost`, and `sysfs_is_cpu_online`.

## Control Flow
The command rejects POWER architectures, parses required-argument options, rejects duplicates, validates perf-bias range 0-15 and turbo range 0-1, and requires at least one parameter. AMD pstate mode and turbo/boost are applied once before per-CPU iteration. Perf-bias and EPP are then applied to each selected online CPU, defaulting to all CPUs if no mask was selected.

## Dependencies
It depends on getopt, uname, helper globals/capability data, sysfs online checks, bitmask selection, and root access enforced by `cpupower.c` for the `set` subcommand.

## Integration Points
This command bridges top-level cpupower option parsing with sysfs/MSR helper writes in `helpers/misc.c` and `helpers/helpers.h` declarations. It shares turbo behavior with `frequency-info` boost reporting.

## Risks
The `--boost` alias maps to the same option as `--turbo-boost`, which is intended but may surprise scripts expecting cpufreq boost semantics. AMD pstate mode is rejected based only on vendor before attempting the sysfs write; unsupported modes are detected by the kernel. EPP string validation is minimal and defers correctness to sysfs. Turbo write failure does not prevent later per-CPU writes unless `ret` is overwritten or returned at the end.

## Test/Build Signals
Runtime tests require root. Cover `--perf-bias` range errors, valid EPP strings, invalid EPP strings, AMD-only mode behavior, Intel and generic boost sysfs paths, offline CPUs, and combinations of global and per-CPU options. Verify with sysfs reads and `cpupower frequency-info --boost` or `--epp`.
