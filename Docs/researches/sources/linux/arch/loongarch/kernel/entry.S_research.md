# Research: sources/linux/arch/loongarch/kernel/entry.S

## Purpose
Implements the LoongArch syscall entry path and the assembly return stubs used after fork and kernel-thread startup.

## Important APIs/Data Structures
Assembly labels/macros: `handle_syscall`, `ret_from_fork_asm`, `ret_from_kernel_thread_asm`.

## Control Flow
Primary assembly entry labels are `handle_syscall`, `ret_from_fork_asm`, `ret_from_kernel_thread_asm`. The main path saves minimal state on syscall entry, switches to the per-CPU kernel stack, materializes a full `pt_regs`, updates thread-info context, calls `do_syscall`, then restores state and returns. The fork and kernel-thread return labels tail-call their C helpers before restoring preserved context. Conditional assembly paths are gated by `CONFIG_KGDB`.

## Dependencies
Direct dependencies visible in this file include `asm/asm.h`, `asm/asmmacro.h`, `asm/loongarch.h`, `asm/regdef.h`, `asm/stackframe.h`, `asm/thread_info.h`, `asm/unwind_hints.h`. Important configuration gates are `CONFIG_KGDB`. Assembly dependencies are particularly sensitive to matching offsets/macros from architecture headers such as register definitions, CSR bit encodings, and stack-frame layout macros.

## Integration Points
It is on the most latency-sensitive kernel entry boundary and must stay synchronized with `struct pt_regs`, thread-info flags, and the generated asm offsets.

## Risks
This code is tightly ABI-coupled: register-save order, offsets, and unwind metadata must stay synchronized with C-visible layouts and tooling expectations. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_KGDB`.

## Test/Build Signals
Build confidence comes from successful assembly plus boot/exception smoke tests, because many failures only surface when the CPU actually enters the corresponding vector or save/restore path.
