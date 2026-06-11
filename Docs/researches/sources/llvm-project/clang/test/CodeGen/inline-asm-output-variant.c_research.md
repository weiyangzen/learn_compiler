# Research: sources/llvm-project/clang/test/CodeGen/inline-asm-output-variant.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-asm-output-variant.c`
Purpose: tests output assembly variant selection independently from inline-asm input syntax. It checks ATT input under `--output-asm-variant=0/1` and Intel input with `-inline-asm=intel`, ensuring emitted assembly is normalized to requested variant. Dependencies are x86 printer variants and preprocessor-controlled source strings. Integration role: covers the backend printer contract rather than parser acceptance. Risk/study note: global-scope asm and function-scope asm are both covered.
