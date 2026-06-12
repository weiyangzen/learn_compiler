# Research: sources/linux/arch/x86/include/asm/idtentry.h

## Purpose
Provides the macro framework that declares and defines x86 IDT, IRQ, sysvec, IST, Xen-callback, and FRED entry handlers, packaging low-level entry boilerplate into reusable forms.

## Important APIs/Data Structures
- Exported or inline routines: `idt_install_sysvec`, `fred_install_sysvec`
- Important macros/constants: `_ASM_X86_IDTENTRY_H`, `IDT_ALIGN`, `DECLARE_IDTENTRY`, `DEFINE_IDTENTRY`, `DECLARE_IDTENTRY_SW`, `DEFINE_IDTENTRY_SW`, `DECLARE_IDTENTRY_ERRORCODE`, `DEFINE_IDTENTRY_ERRORCODE`, `DECLARE_IDTENTRY_RAW`, `DEFINE_IDTENTRY_RAW`, `DEFINE_FREDENTRY_RAW`, `DECLARE_IDTENTRY_RAW_ERRORCODE` (plus 38 more in the file)

## Control Flow
Developers instantiate one of the provided declaration/definition macros; the expansion builds the entry stub, transitions into C with the correct error-code or irq-stack conventions, and optionally wires parallel FRED entry definitions.

## Dependencies
- Direct includes: `<asm/trapnr.h>`, `<linux/entry-common.h>`, `<linux/hardirq.h>`, `<asm/irq_stack.h>`.
- Build signal from the file itself: approximately 781 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Sits at the center of x86 entry code: trap handlers, external interrupts, system vectors, Xen callbacks, and FRED raw handlers are all shaped through these macros.

## Risks
This file encodes the kernel’s interrupt/trap entry contract. Macro-level mistakes can corrupt pt_regs, break noinstr rules, or mis-handle IRQ state across every vector type.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
