# Research: sources/linux/arch/x86/include/asm/extable.h

## Purpose
Defines x86 exception-table entry handling interfaces and fixup typing used to recover from faulting instructions.

## Important APIs/Data Structures
Key callable interfaces: `fixup_exception`, `ex_get_fixup_type`, `early_fixup_exception`, `ex_handler_bpf`. Important types or enums: `exception_table_entry`, `pt_regs`. Notable macros/constants: `_ASM_X86_EXTABLE_H`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup`.

## Control Flow
Fault paths consult exception-table metadata, decode the fixup type, and redirect control to the matching recovery handler.

## Dependencies
Direct dependencies are `asm/extable_fixup_types.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs x86 architecture support includes this header and then calls or expands the exported names directly.

## Risks
Exception fixup bugs can convert recoverable faults into fatal crashes or, worse, resume execution with corrupted state.

## Test/Build Signals
Relevant signals are compile-time coupling to 1 include(s), 4 declared or inline API surface(s), 3 macro/constant definition(s), header size of about 61 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
