# Research: sources/llvm-project/clang/test/CodeGen/X86/attribute-cmpsd-no-error.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/attribute-cmpsd-no-error.c`
- Purpose/config: Negative diagnostic test ensuring `_mm_cmp_ps(a, b, 14)` is accepted inside a function with `__attribute__((target("avx")))` on both x86_64 and i386. The file expects no diagnostics.
- Integration/risks/study notes: The value here is regression protection: some earlier path likely misdiagnosed target-guarded use of compare intrinsics. There are no IR checks, so it only covers semantic acceptance.
