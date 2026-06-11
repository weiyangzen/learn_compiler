# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-inline-asm-return.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-inline-asm-return.cpp`
Purpose: verifies MS inline asm return-value conventions on i686 Windows, including use of `EAX`, `EDX:EAX`, truncation for smaller scalars, bool materialization, and aggregate return via registers. Key symbols are the `f_i64`, `f_i32`, `f_i16`, `f_i8`, `f_i1`, `f_s4`, and `f_s8` functions. Dependencies/integration: x86 asm-block lowering and ABI return conventions. Risks/study notes: very register-order sensitive; reverse-order variants ensure Clang tracks final architectural return state, not statement order artifacts.
