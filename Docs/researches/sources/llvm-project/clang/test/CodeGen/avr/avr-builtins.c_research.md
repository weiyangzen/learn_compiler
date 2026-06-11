# Research: sources/llvm-project/clang/test/CodeGen/avr/avr-builtins.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/avr-builtins.c`
Purpose: checks AVR lowering of bit-manipulation and math builtins to LLVM intrinsics, and also verifies frontend type correctness via a no-diagnostics run with `-Wconversion`. Key symbols are `bitrev*`, `rotleft*`, `rotright*`, `byteswap*`, and `powi/powif/powil`. Integration is builtin-to-intrinsic mapping; study note is that AVR’s `double`/`long double` behavior is visible in the `powi` checks returning `float`.
