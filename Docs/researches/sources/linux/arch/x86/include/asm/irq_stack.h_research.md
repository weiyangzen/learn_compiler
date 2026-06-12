# Research: sources/linux/arch/x86/include/asm/irq_stack.h

## Purpose
Defines the macro machinery for running x86 IRQ and system-vector handlers on the dedicated IRQ stack, including type assertions and calling-convention variants.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_IRQ_STACK_H`, `call_on_stack`, `ASM_CALL_ARG0`, `ASM_CALL_ARG1`, `ASM_CALL_ARG2`, `ASM_CALL_ARG3`, `call_on_irqstack`, `assert_function_type`, `assert_arg_type`, `call_on_irqstack_cond`, `ASM_CALL_SYSVEC`, `SYSVEC_CONSTRAINTS` (plus 7 more in the file)

## Control Flow
Entry code expands `call_on_irqstack*` and the `run_*_on_irqstack_cond` macros to decide whether to trampoline to the IRQ stack and then invoke the chosen handler with the correct ABI.

## Dependencies
- Direct includes: `<linux/ptrace.h>`, `<linux/objtool.h>`, `<asm/processor.h>`.
- Build signal from the file itself: approximately 241 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by low-level entry code to move execution from task stack to IRQ stack for selected vectors, while keeping objtool and calling conventions satisfied.

## Risks
IRQ-stack switching is entry-path sensitive. Wrong register constraints or stack transitions corrupt pt_regs or create unwind and reentrancy failures.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
