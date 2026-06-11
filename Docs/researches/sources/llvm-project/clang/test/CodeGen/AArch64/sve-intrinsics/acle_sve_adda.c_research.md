# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_adda.c

Source group: `group-005122-60d281e70e6b`
Grouped report: `Docs/researches/groups/group-005122-60d281e70e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_adda.c`
Purpose: tests `svadda`, the floating-point horizontal add-accumulate builtin that reduces a predicated vector into a scalar accumulator.

Important symbols/configuration: only `f16/f32/f64` are present. `test_svadda_*` takes `pg`, a scalar `initial`, and a vector `op`; checks verify lowering to `llvm.aarch64.sve.fadda` after predicate narrowing. Unlike most neighboring files, there is no SME `MODE_ATTR` handling here, and the RUN lines omit `-fclang-abi-compat=latest`.

Dependencies: `<arm_sve.h>`, SVE target, Clang/opt/FileCheck.

Integration role: covers scalar-result reduction builtins rather than vector-result predicated ops, so it complements `add`/`addv` by checking a different ABI and intrinsic signature shape.

Risks: reduced configuration coverage versus nearby files means SME/streaming-mode compatibility is not tested here. Scalar return type and accumulator ordering are the main correctness points.

Study notes: use this file to distinguish “accumulate into explicit initial scalar” (`fadda`) from plain vector reduction (`addv`).
