# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-align_value-on-lvalue.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-align_value-on-lvalue.cpp`
Purpose: verifies that loading an lvalue of attributed type `aligned_char` (`char **` with `align_value(0x100000000)`) inserts an alignment assumption and optional UBSan check. Important symbols/configuration: `struct ac_struct { aligned_char a; }` and `load_from_ac_struct`. Dependencies/integration: front-end type attribute propagation into emitted `llvm.assume` and sanitizer diagnostics metadata. Risks/study notes: the enormous 4 GiB alignment constant is chosen to make masking/check math explicit in IR.
