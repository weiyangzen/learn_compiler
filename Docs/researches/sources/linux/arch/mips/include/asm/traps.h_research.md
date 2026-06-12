# Research: sources/linux/arch/mips/include/asm/traps.h

## Purpose
Declares the exported exception and trap handling hooks for MIPS, including registration points for bus-error and NMI handling. It is the public contract between low-level trap entry code and higher-level arch fault logic.

## Important APIs/Data Structures
Callable surface: `mips_set_be_handler`, `register_nmi_notifier`, `reserve_exception_space`, `do_ade`, `do_be`, `do_ov`, `do_fpe`, `do_bp`, `do_tr`, `do_ri`. Key structs: `struct pt_regs`, `struct notifier_block`. Prominent macros/constants: `MIPS_BE_DISCARD`, `MIPS_BE_FIXUP`, `MIPS_BE_FATAL`, `VECTORSPACING`, `nmi_notifier`.

## Control Flow
The header itself is declarative, but it exposes the major trap control points: setup functions, notifier registration, exception-space reservation, and individual handlers such as address error, bus error, overflow, FPE, breakpoint, reserved instruction, CPU, and MSA faults.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by entry code, notifier users, machine-specific bus-error handlers, and subsystems that need to reserve exception vectors or inspect trap types.

## Risks
Prototype and vector-spacing drift are dangerous because trap code crosses assembly/C boundaries and can fail catastrophically if a handler contract changes.

## Test/Build Signals
Extern or inline entry points exposed here include `mips_set_be_handler`, `register_nmi_notifier`, `reserve_exception_space`, `do_ade`, `do_be`, `do_ov`, `do_fpe`, `do_bp`.
