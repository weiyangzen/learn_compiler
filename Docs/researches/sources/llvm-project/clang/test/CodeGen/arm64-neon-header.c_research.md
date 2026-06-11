# Research: sources/llvm-project/clang/test/CodeGen/arm64-neon-header.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-neon-header.c`
Purpose: header integration test for `arm64_neon.h` under Windows/MSVC mode. The key symbol is `test_vld1q_s32_x4`, which must lower directly to `llvm.aarch64.neon.ld1x4.v4i32.p0` and not through a helper like `neon_ld1m4_q32`. Dependency is `arm64_neon.h` with `+neon` and MS-compatibility flags. Integration role: checks that the public header surface expands to the intended builtin path on Windows. Risk/study note: this is a header-implementation regression test more than a backend test.
