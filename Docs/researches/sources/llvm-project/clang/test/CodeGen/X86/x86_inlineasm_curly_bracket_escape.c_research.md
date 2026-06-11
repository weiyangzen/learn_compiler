# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_inlineasm_curly_bracket_escape.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_inlineasm_curly_bracket_escape.c`
Purpose: Ensure extended inline asm correctly escapes literal AVX512 curly-brace syntax for masks/zeroing. Important symbols/config: `test_curly_brackets` with asm string `%{%%k1%}%{z%}`. Dependencies/integration: target CPU `skylake-avx512`; `FileCheck` expects final asm text `%xmm1,%xmm0,%xmm1 {%k1}{z}`. Risks/study notes: parser/pretty-printer regression test, not semantic codegen.
