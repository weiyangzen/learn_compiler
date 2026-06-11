# Research: sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-globals.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-globals.c`
Purpose: exercises global-address redirection rules under secure hotpatching, including pointer-containing globals, const globals, string literals, indexed addresses, PHI nodes, and constant-expression subtraction. Important symbols are `g_data`, `g_this_is_const`, `g_has_pointers`, and hotpatched functions `hp1`..`hp_const_ptr_sub`; `__ref_*` indirections are the main expected artifacts. Integration role: validates selective rewriting of global addresses in emitted assembly, especially through control flow joins and arithmetic. Risk/study note: this is a high-value behavioral test because redirection errors would be ABI-visible and subtle.
