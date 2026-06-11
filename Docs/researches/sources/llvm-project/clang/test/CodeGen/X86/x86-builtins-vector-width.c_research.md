# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-builtins-vector-width.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-builtins-vector-width.c`
Purpose: Ensure X86 builtins force or respect function `min-legal-vector-width` attributes. Important symbols/config: typedefs `V2LLi/V4LLi`, functions `foo/goo/hoo`, builtins `__builtin_ia32_undef128/undef256`, explicit `__min_vector_width__` attributes. Dependencies/integration: checks final function attributes `128` vs `256` on i686 target. Risks/study notes: targeted at attribute inference rules rather than codegen of the builtin values themselves.
