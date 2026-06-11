# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-vector-width.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-vector-width.c`
Purpose: Infer function `min-legal-vector-width` from return types, argument types, and calls involving 128/256-bit vector types. Important symbols/config: `foo/goo/hoo/joo/koo/loo/moo/noo`, prototypes `ret_128/ret_256/arg_128/arg_256`. Dependencies/integration: plain i686 CodeGen; checks attribute propagation without any X86 builtin usage. Risks/study notes: complements builtin/asm vector-width tests by showing type-driven inference alone.
