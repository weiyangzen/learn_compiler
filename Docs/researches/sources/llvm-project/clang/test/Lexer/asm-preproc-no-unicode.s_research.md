# Research: sources/llvm-project/clang/test/Lexer/asm-preproc-no-unicode.s

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/asm-preproc-no-unicode.s`
Purpose: regression test that assembler-with-cpp preprocessing does not misread `\u` in macro bodies as a Unicode escape. Important symbols/config: `.macro foo, u` and `.word \u`, with `CHECK-NOT` for the usual lexer warning. Dependencies/integration: covers alternate lexer mode `-xassembler-with-cpp`. Risks/study notes: assembler tokenization must stay distinct from C/C++ string/char escape logic.
