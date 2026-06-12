# Research: sources/linux/arch/x86/kernel/fpu/init.c

## Purpose
This file performs boot-time x86 FPU initialization. It probes for FPU presence when CPUID is unavailable, programs CR0/CR4, establishes legacy and xstate sizing, initializes `init_fpstate`, and computes the final `task_struct` size that embeds `struct fpu`.

## Important APIs/data structures
- `fpu__init_cpu_generic()` and `fpu__init_cpu()`: per-CPU control-register and xstate setup.
- `fpu__probe_without_cpuid()`: fallback FPU presence probe.
- `fpu__init_system_early_generic()`, `fpu__init_system_generic()`, and `fpu__init_system_xstate_size_legacy()`: staged system-wide initialization helpers.
- `fpu__init_task_struct_size()`: computes `arch_task_struct_size`.
- `mxcsr_feature_mask`: boot-time discovered SSE MXCSR validity mask.
- `fpu__init_system()`: top-level boot CPU initialization entry.

## Control flow
- Early init sets `TIF_NEED_FPU_LOAD`, probes for FPU presence without CPUID if necessary, and halts the system if no FPU or math emulation is available.
- CPU init programs CR4 `OSFXSR`/`OSXMMEXCPT`, clears CR0 `TS`/`EM` as appropriate, does `fninit`, initializes xstate on the CPU, and marks kernel FPU usage allowed.
- System-generic init seeds `init_fpstate` using legacy defaults and derives the MXCSR feature mask from `fxsave`.
- Legacy size setup determines default fpstate sizes for no-FPU, x87-only, or FXSR systems; later xstate init can expand those values.
- Final task-size computation replaces the static fpregs union size with the dynamically determined default fpstate size.

## Dependencies
- Public FPU API, TLB/setup headers, task/thread sizing globals, and local `internal.h`, `legacy.h`, and `xstate.h`.

## Integration points
- Provides the foundation for all later FPU task allocation and xstate management.
- Supplies `arch_task_struct_size`, which affects task allocation layout across the architecture.
- Coordinates with `xstate.o` for modern feature sizing and per-CPU xstate enablement.

## Risks
- Boot-time ordering matters: the FPU must be operational before later xstate setup, and task-struct sizing must occur after the final default size is known.
- A wrong MXCSR mask or fpstate size poisons ptrace, signals, task allocation, and context switching globally.

## Test/build signals
- Early boot logs and the absence of panics on non-standard CPUs are primary runtime signals.
- Coverage should include CPUs with and without XSAVE/FXSR, legacy fallback cases, and debug checks around task-struct sizing.
