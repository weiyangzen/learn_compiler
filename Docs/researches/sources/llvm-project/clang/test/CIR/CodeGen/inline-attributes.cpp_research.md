# Research: sources/llvm-project/clang/test/CIR/CodeGen/inline-attributes.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/inline-attributes.cpp`
- Purpose: verifies function inlining attributes map into CIR and LLVM: `always_inline`, `inline_hint`, `noinline`, and default none.
- Important symbols: `always_inline_function`, `inline_hint_function`, `noinline_function`, `regular_function`, and global function pointers forcing emission.
- Dependencies/integration: checks CIR function attrs (`always_inline`, `inline_hint`, `no_inline`) and LLVM function attribute strings.
- Risks/study notes: this is emission-only; it does not test that any caller is actually inlined.
