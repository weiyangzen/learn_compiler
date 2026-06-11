# Research: sources/llvm-project/clang/test/Driver/fexcess-precision.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fexcess-precision.c`
Lit driver test for `-fexcess-precision=` lowering across `i386`, `x86_64`, and `aarch64`, using both `%clang` and `%clang_cl` with `-###`. Important checks are the derived cc1 flags `-ffloat16-excess-precision=` / `-fbfloat16-excess-precision=` for `fast|standard|none`, plus target-specific rejections of `16` and `none`; this integrates with driver option parsing and target gating, and the main risk is silent drift between frontend spellings and driver validation.
