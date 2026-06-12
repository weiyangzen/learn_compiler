# Research: sources/linux/arch/sparc/kernel/trampoline_32.S

## Purpose
This file contains the 32-bit SPARC secondary-CPU boot trampolines for Sun4m, Sun4d, and LEON systems. Each entry initializes minimal processor state left by firmware, selects the correct trap base and current task pointer, enables traps, pokes the MMU/cache setup routine, and jumps into the common `smp_callin()` path.

## Important APIs/data structures
- Entry points: `sun4m_cpu_startup`, `sun4d_cpu_startup`, `leon_smp_cpu_startup`, plus `cpu1_startup`, `cpu2_startup`, `cpu3_startup`.
- Shared panic label: `smp_panic`.
- External state: `current_set`, `smp_penguin_ctable`, `trapbase*`, `poke_srmmu`, `smp_callin`, `cpu_panic`.
- CPU-ID source specifics:
  - Sun4m: implicit per-entry trapbase selection
  - Sun4d: `SUN4D_BOOTBUS_CPUID`
  - LEON: `%asr17`

## Control flow
- Each trampoline sets a sane privileged `%psr`, initializes `%wim`, and writes the trap base register.
- It determines the current CPU’s thread pointer by indexing `current_set`, then builds a stack pointer at the top of that thread’s kernel stack.
- Traps are enabled by setting `PSR_ET`, low-level MMU/cache init is performed through the `poke_srmmu` callback, and control transfers to `smp_callin()`.
- If `smp_callin()` ever returns, execution falls into `smp_panic`, which calls `cpu_panic()`.

## Dependencies
- SPARCv8 low-level register definitions and assembly macros.
- The common SMP bring-up code in `smp_32.c`.
- PROM/context-table state for LEON and Sun4d startup.

## Integration points
- `smp4m_boot_one_cpu()` and `smp4d_boot_one_cpu()` in backend C code point PROM at these entry addresses.
- Uses `current_set[]` populated by the boot CPU before launch.
- Relies on later C code to finish full CPU-online sequencing.

## Risks
- Any mismatch between the boot C code’s expected trampoline layout and the actual entry sequencing will strand secondary CPUs.
- This code runs before most kernel services exist, so wrong stack, trapbase, or CPU-ID setup usually results in silent hangs.
- The Sun4m backend depends on separate entry labels for CPUs 1..3, encoding platform limits into trampoline layout.

## Test/build signals
- Runtime success is binary: the target CPU must reach `smp_callin()` and set its handshake state.
- Build signal is successful assembly with correct exported labels for PROM startup callbacks.
