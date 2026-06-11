# Research: sources/llvm-project/clang/test/CodeGen/inline-asm-size-zero.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-asm-size-zero.c`
Purpose: negative test for invalid inline-asm output tied to an incomplete array object. `foo` declares `extern long bar[];` and uses `"=r"(bar)`, expecting `output size should not be zero`. Dependency is semantic checking during `-S -verify`. Integration role: protects type-size validation before CodeGen. Risk is narrow but ABI-relevant: incomplete types must not be treated as zero-width outputs.
