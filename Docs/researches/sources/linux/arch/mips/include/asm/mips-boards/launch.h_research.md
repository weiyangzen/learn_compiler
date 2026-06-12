# Research: sources/linux/arch/mips/include/asm/mips-boards/launch.h

## Purpose
This header defines the boot mailbox format used to launch secondary CPUs on MIPS boards that rely on a shared `cpulaunch` structure and polling protocol.

## Important APIs/data structures
- `struct cpulaunch`: fields `pc`, `gp`, `sp`, `a0`, padding, and `flags`.
- Assembly offsets `LAUNCH_PC`, `LAUNCH_GP`, `LAUNCH_SP`, `LAUNCH_A0`, `LAUNCH_FLAGS`.
- Flag bits `LAUNCH_FREADY`, `LAUNCH_FGO`, `LAUNCH_FGONE`.
- Shared mailbox base `CPULAUNCH`, count `NCPULAUNCH`, and polling interval `LAUNCHPERIOD`.

## Control flow
The implied secondary-CPU startup flow is:
1. Primary CPU writes entry state into a `struct cpulaunch` slot.
2. It sets readiness/go flags in `flags`.
3. Secondary CPU polls the mailbox every `LAUNCHPERIOD` count cycles.
4. The secondary CPU consumes the register values and updates flags to acknowledge completion.

## Dependencies
- No explicit includes beyond the usual compilation environment.
- Shared between C and assembly code, hence the dual definitions.

## Integration points
- Used by SMP bring-up code, boot trampolines, and assembly startup paths for secondary VPEs/cores.

## Risks
- The structure layout and assembly offsets must stay in lockstep.
- The hard-coded padding assumes a cache-line strategy; changing word size or alignment rules without care can reintroduce cache thrashing.
- Polling-based startup is sensitive to cache coherency and memory-ordering issues.

## Test/build signals
- Build signal is consistent use from both C and assembly SMP startup code.
- Runtime signals are successful secondary CPU bring-up and correct handoff of `pc/gp/sp/a0`.
