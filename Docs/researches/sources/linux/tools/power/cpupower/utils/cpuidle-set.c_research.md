# Research: sources/linux/tools/power/cpupower/utils/cpuidle-set.c

## Purpose
This file implements `cpupower idle-set`, the write command for enabling and disabling cpuidle states. It supports individual state enable/disable, disabling states by latency threshold, and enabling all disabled states.

## Important APIs/Data Structures
The command entry is `cmd_idle_set`. Options are represented by `info_opts`: `--disable`, `--enable`, `--disable-by-latency`, and `--enable-all`. It uses libcpuidle APIs `cpuidle_state_count`, `cpuidle_is_state_disabled`, `cpuidle_state_latency`, and `cpuidle_state_disable`.

## Control Flow
The parser enforces exactly one operation mode and validates numeric arguments. It snapshots CPU state, defaults to all CPUs if no CPU list was selected, skips offline CPUs, and ignores CPUs with no idle states. For direct enable/disable it writes one state. For latency mode it walks every idle state and disables states whose latency is at or above the threshold while re-enabling lower-latency states that were disabled. `--enable-all` re-enables every disabled state.

## Dependencies
It depends on libcpuidle, libcpufreq headers for shared build context, cpupower helper globals, bitmask operations, and root access enforced by the main dispatcher.

## Integration Points
`cpupower.c` registers `idle-set` as a root-only subcommand. `misc.c` supplies CPU online/offline bitmask management and final offline CPU reporting. The sysfs helper ultimately performs the writes to `cpuX/cpuidle/stateY/disable` in typical builds.

## Risks
No explicit operation mode produces the default error branch after iterating CPUs rather than being rejected immediately. The direct state id is not range-checked before the per-CPU write, so failures are reported per CPU. Formatting indentation is uneven around `printf` calls, which increases maintenance risk but does not change behavior. Kernel support for cpuidle disabling varies and may return `-2`.

## Test/Build Signals
Build should link against cpuidle write APIs. Runtime tests require root and should cover enabling/disabling valid and invalid state ids, latency threshold boundaries, all-enable behavior, kernels lacking the disable file, and selected masks containing offline CPUs.
