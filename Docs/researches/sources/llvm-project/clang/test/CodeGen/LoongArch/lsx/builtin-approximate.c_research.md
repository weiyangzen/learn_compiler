# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin-approximate.c

Source group: `group-005168-bbac566cbb7a`
Grouped report: `Docs/researches/groups/group-005168-bbac566cbb7a_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin-approximate.c`
- Purpose: companion `CodeGen` test validating that the raw Clang LSX builtins for approximate reciprocal and reciprocal-square-root estimate lower to the correct LLVM intrinsics.
- Configuration: same `// RUN:` pattern as the alias test: `loongarch64`, `+lsx`, `+frecipe`, `-O2`, emit LLVM IR, verify with `FileCheck`.
- Important symbols/configuration: local vector typedefs define `v4f32` and `v2f64` as 128-bit aligned vectors. The tested wrappers call `__builtin_lsx_vfrecipe_s`, `__builtin_lsx_vfrecipe_d`, `__builtin_lsx_vfrsqrte_s`, and `__builtin_lsx_vfrsqrte_d`.
- Dependencies: no header include; this file exercises frontend builtin recognition directly. Expected IR still depends on the LoongArch LLVM intrinsics named `llvm.loongarch.lsx.*`.
- Integration role: isolates builtin-to-IR lowering independent of `<lsxintrin.h>`. Together with the alias test, it separates failures in builtin lowering from failures in header alias definitions.
- Risks: very focused scope; it does not validate parsing failures, feature gating, or machine instruction emission. Since the typedefs are local, this test would not catch regressions in the public header typedefs or alias declarations.
- Study notes: the file is useful as the minimal reference for how LSX floating-vector builtins are represented in Clang tests: define vector typedefs locally, call one builtin per wrapper, and check only the IR intrinsic call plus coercion pattern.
