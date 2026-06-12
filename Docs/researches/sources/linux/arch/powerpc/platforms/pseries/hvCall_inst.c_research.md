# Research: sources/linux/arch/powerpc/platforms/pseries/hvCall_inst.c

## Purpose
This file adds hypervisor-call instrumentation for pSeries by collecting per-CPU, per-opcode timing and count statistics and exposing them via debugfs.

## Important APIs/data structures
`struct hcall_stats` stores call count, total timebase cycles, total PURR cycles, and start timestamps. The main state is `DEFINE_PER_CPU(struct hcall_stats[HCALL_STAT_ARRAY_SIZE], hcall_stats)`. `probe_hcall_entry()` and `probe_hcall_exit()` are trace callbacks, while the seq-file helpers `hc_start()`, `hc_next()`, and `hc_show()` render results to debugfs.

## Control flow
During init, `hcall_inst_init()` checks that the system is running in an LPAR, registers trace callbacks for hcall entry and exit, creates the `hcall_inst` debugfs directory, and publishes one file per possible CPU. On every traced hypervisor call, the entry probe snapshots `mftb()` and `PURR`, and the exit probe increments the relevant opcode slot, accumulating elapsed wall and CPU time. Userspace reads the per-CPU file through seq-file iteration over the opcode array, emitting only slots with non-zero call counts.

## Dependencies
The file depends on hypervisor call tracepoints, per-CPU storage, debugfs, seq-file support, and PURR availability detection through CPU feature flags.

## Integration points
It relies on the trace hooks inserted by `hvCall.S` when tracepoints are enabled. The resulting debugfs interface is a platform diagnostics tool rather than a functional dependency for other subsystems.

## Risks
Instrumentation overhead applies to every traced hcall and is global once enabled. Statistics are per-CPU arrays indexed directly by opcode/4, so assumptions about opcode layout must match the hcall ABI. Systems without PURR still expose output, but with reduced timing fidelity.

## Test/build signals
`machine_device_initcall(pseries, hcall_inst_init)` enables the feature when `CONFIG_HCALL_STATS` and LPAR support are present. Successful runtime signals include a populated `hcall_inst` debugfs directory and changing counters while hcall-heavy workloads run.
