# Research: sources/linux/arch/x86/include/asm/unwind_hints.h

## Purpose
Defines the assembler and C macros used to annotate x86 code with ORC/objtool unwind metadata hints.

## Important APIs/Data Structures
Assembler-facing macros include `UNWIND_HINT_END_OF_STACK`, `UNWIND_HINT_UNDEFINED`, `UNWIND_HINT_ENTRY`, `UNWIND_HINT_REGS`, `UNWIND_HINT_IRET_REGS`, `UNWIND_HINT_IRET_ENTRY`, `UNWIND_HINT_FUNC`, `UNWIND_HINT_SAVE`, and `UNWIND_HINT_RESTORE`. The non-assembler side provides reduced wrappers for `UNWIND_HINT_UNDEFINED`, `UNWIND_HINT_FUNC`, `UNWIND_HINT_SAVE`, and `UNWIND_HINT_RESTORE`.

## Control Flow
The file does not execute at runtime; instead it drives build-time metadata generation. Assembly authors place these macros at important control-flow points, and objtool/ORC consume the encoded register, offset, and type information to construct unwind tables that the runtime unwinder later follows.

## Dependencies
It depends on `linux/objtool.h` and local ORC type definitions from `orc_types.h`. The assembler branch assumes specific register names and ORC register constants.

## Integration Points
This header is an integration point between handwritten x86 assembly and the ORC unwinder/tooling pipeline. It also cooperates with `VALIDATE_UNRET_BEGIN`, showing a link to return-flow validation tooling in entry code.

## Risks
Bad hints do not usually fail loudly at compile time unless they use an invalid base register; instead they can poison unwind metadata and produce misleading stack traces or break live exception unwinding. The `extra`, `partial`, and `signal` arguments on register-frame hints are especially easy to misuse if the exact frame shape is misunderstood.

## Test/Build Signals
Successful objtool processing and ORC table generation are the primary build signals. Runtime confidence comes from accurate unwinding through assembly-heavy paths such as entry code, interrupt returns, and special frame save/restore sequences.
