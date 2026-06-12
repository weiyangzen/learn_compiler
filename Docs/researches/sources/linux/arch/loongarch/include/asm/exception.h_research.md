# Research: sources/linux/arch/loongarch/include/asm/exception.h

## Purpose
Defines the LoongArch-side contract for exception entry/dispatch declarations. The file comment highlights __asm_exception_h.

## Important APIs/Data Structures
- functions/hooks: show_registers, cache_parity_error, do_ade, do_ale, do_bce, do_bp, do_ri, do_fpu, do_fpe, do_lsx

## Control Flow
The declarations map low-level trap vectors onto typed handlers such as address, breakpoint, syscall, vector interrupt, and floating-point paths, making the runtime flow go from assembly entry stubs to C handlers and then back through exception-return logic.

## Dependencies
- includes: <asm/ptrace.h>, <linux/kprobes.h>

## Integration Points
Integrated by the interrupt and exception entry code, where the saved register frame, local IRQ state, vector dispatch, and deferred IRQ work all need a shared architecture vocabulary.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from architecture build coverage and from runtime fault, tracing, or interrupt paths reaching the expected handlers without corrupting the saved register frame.
