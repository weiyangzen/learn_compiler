# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-approximate-alias.c

Source group: `group-005166-100d645e437f`
Grouped report: `Docs/researches/groups/group-005166-100d645e437f_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-approximate-alias.c`

Purpose: codegen regression test for LASX approximate-operation intrinsic aliases exposed through `lasxintrin.h`. It verifies that the public alias names lower to the expected LoongArch LLVM intrinsics when both `+lasx` and `+frecipe` are enabled.

Important symbols/configuration:
- `RUN`: `%clang_cc1 -triple loongarch64 -target-feature +lasx -target-feature +frecipe -O2 -emit-llvm`
- Included dependency: `#include <lasxintrin.h>`
- Tested wrappers: `xvfrecipe_s`, `xvfrecipe_d`, `xvfrsqrte_s`, `xvfrsqrte_d`
- Alias intrinsics under test: `__lasx_xvfrecipe_s/d`, `__lasx_xvfrsqrte_s/d`
- `FileCheck` asserts calls to `@llvm.loongarch.lasx.xvfrecipe.s/.d` and `@llvm.loongarch.lasx.xvfrsqrte.s/.d`
- Checks also pin ABI details: `sret`, 32-byte alignment, load/store shape, and omnipotent-char TBAA metadata

Dependencies:
- LASX intrinsic header definitions
- Clang LoongArch builtin lowering
- LLVM intrinsic names for LASX approximate reciprocal and reciprocal-square-root estimate ops

Integration role:
- Sits at the header-to-builtin boundary: it proves the alias layer in `lasxintrin.h` maps to the same backend IR as native builtins.
- Complements direct-builtin coverage in `builtin-approximate.c`.

Risks:
- Auto-generated IR checks are brittle to harmless ABI/IR formatting changes.
- Validates lowering shape, not numerical behavior.
- Coverage is narrow: only four approximate instructions and only the enabled-feature path.

Study notes:
- The main distinction from the companion file is the source surface: alias macros/functions from the header rather than raw `__builtin_lasx_*`.
- The required `+frecipe` feature suggests these ops are gated beyond baseline LASX support.
