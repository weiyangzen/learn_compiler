# Research: sources/linux/arch/x86/include/asm/traps.h

## Purpose
Exposes the public x86 trap-handling helper API used by entry code and exception handlers, including 64-bit register-frame repair hooks, bug handling, and a few small helper routines for debug exceptions and interrupt-state restoration.

## Important APIs/Data Structures
Key exported functions are `sync_regs()`, `fixup_bad_iret()`, `vc_switch_off_ist()`, `ibt_selftest()`, `ibt_selftest_noendbr()`, `handle_invalid_op()`, `handle_bug()`, `math_emulate()`, `fault_in_kernel_space()`, and `handle_stack_overflow()`. Inline helpers include `get_si_code()` for translating debug-register condition bits into `TRAP_TRACE`, `TRAP_HWBKPT`, or `TRAP_BRKPT`, plus `cond_local_irq_enable()` and `cond_local_irq_disable()`.

## Control Flow
Trap-entry code can call the 64-bit helpers to synchronize or repair `pt_regs` frames before higher-level handling. Bug and invalid-op paths branch through `handle_bug()` or `handle_invalid_op()`, and handlers that temporarily alter IRQ state can restore it conditionally using the saved `EFLAGS.IF` bit via the inline helpers.

## Dependencies
The header depends on context tracking, kprobes, debug-register definitions, IDT entry helpers, x86 signal codes, and page-fault flag definitions through `asm/trap_pf.h`. Several declarations are only meaningful on `CONFIG_X86_64` or with feature-specific configs like `CONFIG_VMAP_STACK` and `CONFIG_X86_F00F_BUG`.

## Integration Points
It sits at the interface between low-level entry/IDT code and higher-level trap, bug, and signal-delivery code. Debug exception handling, IBT self-tests, VMAP-stack overflow handling, and #VC entry transitions all consume declarations from this file.

## Risks
These helpers operate on register frames and IRQ state, so misuse can corrupt exception unwinding or re-enable interrupts in the wrong context. The debug `get_si_code()` helper also assumes the caller passes a DR6-like condition bitmap with the expected bit meanings.

## Test/Build Signals
Config guards such as `CONFIG_X86_64`, `CONFIG_VMAP_STACK`, and `CONFIG_X86_F00F_BUG` are the main build signals. Runtime validation is indirect: exception recovery, bug trapping, stack-overflow handling, and debug signal classification must all behave coherently.
