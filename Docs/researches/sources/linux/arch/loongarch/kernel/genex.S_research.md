# Research: sources/linux/arch/loongarch/kernel/genex.S

## Purpose
Implements the general exception, interrupt, and idle-entry assembly vectors that save state and dispatch into C handlers.

## Important APIs/Data Structures
Assembly labels/macros: `__arch_cpu_idle`, `handle_vint`, `except_vec_cex`, `build_prep_badv`, `build_prep_fcsr`, `build_prep_none`, `BUILD_HANDLER`, `handle_`, `handle_sys`.

## Control Flow
Primary assembly entry labels are `__arch_cpu_idle`, `handle_vint`, `except_vec_cex`, `build_prep_badv`, `build_prep_fcsr`, `build_prep_none`, `BUILD_HANDLER`, `handle_`. The file builds exception handlers through macros: vector entry saves state, captures exception-specific context such as BADV or FCSR when needed, dispatches to `do_*` C handlers, and returns through the common restore path. It also special-cases the idle interrupt window to avoid re-entering idle after an interrupt has made rescheduling necessary.

## Dependencies
Direct dependencies visible in this file include `asm/asm.h`, `asm/asmmacro.h`, `asm/loongarch.h`, `asm/regdef.h`, `asm/fpregdef.h`, `asm/stackframe.h`, `asm/thread_info.h`. Assembly dependencies are particularly sensitive to matching offsets/macros from architecture headers such as register definitions, CSR bit encodings, and stack-frame layout macros.

## Integration Points
It is on the most latency-sensitive kernel entry boundary and must stay synchronized with `struct pt_regs`, thread-info flags, and the generated asm offsets.

## Risks
This code is tightly ABI-coupled: register-save order, offsets, and unwind metadata must stay synchronized with C-visible layouts and tooling expectations.

## Test/Build Signals
Build confidence comes from successful assembly plus boot/exception smoke tests, because many failures only surface when the CPU actually enters the corresponding vector or save/restore path.
