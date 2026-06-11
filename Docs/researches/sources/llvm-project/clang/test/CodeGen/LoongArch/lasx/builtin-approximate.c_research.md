# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-approximate.c

Source group: `group-005166-100d645e437f`
Grouped report: `Docs/researches/groups/group-005166-100d645e437f_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-approximate.c`

Purpose: direct codegen regression test for LASX approximate builtins without going through `lasxintrin.h`. It checks frontend recognition and lowering of the raw `__builtin_lasx_*` entry points.

Important symbols/configuration:
- `RUN`: same `loongarch64`, `+lasx`, `+frecipe`, `-O2`, `-emit-llvm` pipeline as the alias test
- Local vector typedefs define the ABI surface explicitly:
  - `v8f32 __attribute__((vector_size(32), aligned(32)))`
  - `v4f64 __attribute__((vector_size(32), aligned(32)))`
- Tested builtins:
  - `__builtin_lasx_xvfrecipe_s/d`
  - `__builtin_lasx_xvfrsqrte_s/d`
- `FileCheck` expects the same LLVM intrinsics and the same load/call/store + `sret` ABI pattern as the alias test

Dependencies:
- Clang builtin definitions for LoongArch LASX
- LLVM LoongArch LASX intrinsics
- No header dependency; this isolates builtin lowering from header aliasing

Integration role:
- Validates the builtin frontend contract directly.
- Acts as the base case that the alias-based test should match.

Risks:
- Like the alias file, this is structural IR coverage only.
- The duplicated checks are intentional but can create update overhead when ABI or IR details change.
- Manual typedefs mean this file does not test the canonical public header types.

Study notes:
- Compare this with `builtin-approximate-alias.c` to separate failures in builtin lowering from failures in header alias exposure.
- The repeated TBAA checks show the test also cares about memory-access metadata stability, not just intrinsic selection.
