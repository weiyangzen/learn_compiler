# Research: sources/linux/arch/arm64/include/asm/mpam.h

## Purpose
Implements the arm64 task- and CPU-facing helpers for MPAM resource partitioning state so scheduler context switches can program per-thread and per-CPU MPAM register values when resctrl is active.

## Important APIs/Data Structures
Important interfaces are the static key `mpam_enabled`, per-CPU variables `arm64_mpam_default` and `arm64_mpam_current`, `arm64_mpam_global_default`, and helpers `__mpam_regval()`, `mpam_set_cpu_defaults()`, `mpam_get_regval()`, `mpam_set_task_partid_pmg()`, and `mpam_thread_switch()`.

## Control Flow
When enabled, task and CPU defaults are encoded into `MPAM0_EL1`-style register values. On context switch, `mpam_thread_switch()` loads the task’s requested PARTID/PMG tuple, substitutes the CPU default when the task sits in the resctrl default group, compares it to the current per-CPU programmed value, and only rewrites `SYS_MPAM1_EL1`, optionally `SYS_MPAMSM_EL1`, and `SYS_MPAM0_EL1` if the value changed.

## Dependencies
Depends on `linux/arm_mpam.h`, bitfield helpers, static keys, per-CPU state, scheduler task state, `asm/sysreg.h`, and optional SME support.

## Integration Points
Integrated with scheduler context-switch code and the resctrl filesystem, which updates task and CPU MPAM values that this header’s helpers then consume.

## Risks
The comments already highlight a race risk: mismatched PARTID and PMG values can be observed if updates are not atomic from the switch path’s perspective. Because these values influence cache and memory partitioning, programming stale or mixed values can mis-account resource ownership.

## Test/Build Signals
Signals are successful `CONFIG_ARM64_MPAM` builds, correct resctrl-driven partition switching on task migration, and stable MPAM register programming across context switches.
