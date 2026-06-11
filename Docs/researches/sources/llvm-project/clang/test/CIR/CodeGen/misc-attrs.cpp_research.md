# Research: sources/llvm-project/clang/test/CIR/CodeGen/misc-attrs.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/misc-attrs.cpp`
- Purpose: verifies selected function attributes and call-site attributes survive into CIR and LLVM IR.
- Important symbols/configuration: attributes tested include `returns_twice`, `cold`, `hot`, `noduplicate`, `convergent`, `no_caller_saved_registers`, `leaf`/`nocallback`, and `modular_format`; `caller()` checks call-site propagation.
- Dependencies/integration: bridges Clang attributes to CIR function attrs, CIR call attrs, and LLVM attribute groups/string attrs.
- Risks/study notes: some source spellings intentionally map to different internal names (`leaf` -> `nocallback`, `modular_format` -> LLVM `"modular-format"`); those translations are the real contract being tested.
