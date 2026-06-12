# Research: sources/linux/tools/power/cpupower/utils/cpuidle-info.c

## Purpose
This file implements `cpupower idle-info`, the read-only cpuidle reporting command. It prints global cpuidle driver/governor information and per-CPU idle state names, descriptions, latency, residency, usage, total time, and disabled status.

## Important APIs/Data Structures
The command entry is `cmd_idle_info`. It uses libcpuidle functions such as `cpuidle_get_driver`, `cpuidle_get_governor`, `cpuidle_state_count`, `cpuidle_state_name`, `cpuidle_state_desc`, `cpuidle_state_latency`, `cpuidle_state_residency`, `cpuidle_state_usage`, `cpuidle_state_time`, and `cpuidle_is_state_disabled`. `info_opts` supports `--silent` and `--proc`.

## Control Flow
The command parses at most one output-specific option. With no selected CPUs it defaults to `base_cpu`. Default mode prints the global driver/governor, then verbose per-state details for each selected online CPU. `--silent` suppresses detailed per-state output. `--proc` prints a legacy-style C-state table for each selected CPU.

## Dependencies
It depends on libcpuidle, sysfs online checks, bitmask iteration, helper gettext macros, and the global CPU selection initialized by `cpupower.c`.

## Integration Points
`cpupower.c` dispatches `idle-info` to this file. The cpuidle sysfs helper in `helpers/sysfs.c` backs many libcpuidle calls in the broader cpupower build. Its output is complementary to the `monitor` command's interval-based idle residency view.

## Risks
`cpuidle_exit` ignores its `fail` argument and always exits failure, which is acceptable for parse errors but misleading. Disabled-state errors below zero are collapsed to enabled in verbose output for older kernels. The legacy proc output uses a fixed `max_allowed_cstate` placeholder rather than querying a real constraint.

## Test/Build Signals
Build should find libcpuidle symbols. Runtime smoke tests include `cpupower idle-info`, `--silent`, and `--proc` with both online and offline CPUs. Systems without cpuidle states should print the explicit no-states messages instead of crashing.
