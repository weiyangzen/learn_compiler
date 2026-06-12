# Research: sources/linux/arch/alpha/kernel/head.S

## Purpose
This file contains the earliest Alpha kernel entry code. It establishes the global pointer and initial stack, jumps into `start_kernel`, provides the SMP secondary-CPU entry path, and exposes small PAL console-service wrappers used by SRM-based interrupt masking.

## Important APIs/Data Structures
- `__start` / `_stext`: primary kernel entry point.
- `__smp_callin`: secondary CPU entry used on SMP systems after SRM has loaded the target HWPCB.
- `cserve_ena` and `cserve_dis`: thin wrappers around `PAL_cserve` service codes 52 and 53.
- `halt`: dedicated symbol that executes `PAL_halt`.
- Uses `init_thread_union` and `SIZEOF_PT_REGS` to position the initial stack.

## Control Flow
At boot, `__start` loads the kernel GP with `ldgp`, points register `$8` at `init_thread_union`, sets the initial stack pointer to the top of that thread-union area minus the `pt_regs` save area, and calls `start_kernel`. If `start_kernel` ever returns, the code halts via PAL. On SMP builds, `__smp_callin` reloads GP, reads the per-CPU UNIQUE value containing the target idle task’s PCBB, performs `PAL_swpctx`, reconstructs `current` from the stack, and calls `smp_callin`, halting if that returns. The service wrappers simply move the irq number into the PAL calling convention and invoke `PAL_cserve`.

## Dependencies
- PAL operation numbers from `<asm/pal.h>`.
- stack/layout constants from `<asm/asm-offsets.h>` and `<asm/setup.h>`.
- `start_kernel`, `smp_callin`, and `init_thread_union` are defined elsewhere in the architecture/kernel core.

## Integration Points
- This is the first architecture-specific code executed after the bootloader/PAL hands off control.
- `irq_srm.c` depends on `cserve_ena` and `cserve_dis` to mask/unmask SRM-managed interrupts.
- SMP bring-up depends on `__smp_callin`.

## Risks
- Stack and GP setup are extremely early and cannot rely on runtime infrastructure; any offset mismatch prevents boot.
- The SMP path assumes the SRM console preloaded a valid HWPCB and UNIQUE register.
- `cserve_ena/dis` are tiny but ABI-sensitive wrappers; wrong service numbers would break SRM interrupt control.

## Test/Build Signals
- Build signals: Alpha assembler/linker must resolve core symbols like `start_kernel` and `smp_callin`.
- Runtime signals: successful boot to `start_kernel`, successful secondary CPU bring-up, and functioning SRM interrupt masking.
- No tests exist here; validation is entirely through boot behavior.
