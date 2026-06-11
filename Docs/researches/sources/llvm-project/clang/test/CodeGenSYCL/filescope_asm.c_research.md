# Research: sources/llvm-project/clang/test/CodeGenSYCL/filescope_asm.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/filescope_asm.c`
- Purpose: Confirms file-scope inline asm is ignored during device-side SYCL compilation.
- Important symbols/config: single `__asm__("foo");`, `CHECK-NOT: module asm "foo"`.
- Dependencies/integration/risk: Tiny negative test protecting device compilation hygiene. Risk would be unsupported module asm leaking into device IR.
