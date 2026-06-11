# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRCallingConv.td

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRCallingConv.td`
Purpose: declares AVR calling-convention fragments and callee-saved register sets in TableGen.

Important symbols/configuration: `RetCC_AVR_BUILTIN` special-cases runtime return values (`i8` via `R24/R25`, `i16` via `R23R22/R25R24`). `ArgCC_AVR_Vararg` forces varargs to stack with byte alignment rules. Callee-saved sets differ for normal/tiny and interrupt/tiny-interrupt cases (`CSR_Normal`, `CSR_NormalTiny`, `CSR_Interrupts`, `CSR_InterruptsTiny`).

Dependencies/integration: complements custom C++ calling-convention code noted in comments; these records feed generated calling-convention tables and register-save policies.

Risks/study notes: comments explicitly say “normal functions use a special calling convention, solved in code,” so this file is only part of the ABI story. Runtime builtin returns are atypical and worth cross-checking against lowering/legalization when studying libcall behavior.
