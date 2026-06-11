# Research: sources/llvm-project/clang/test/Sema/rvv-andes-required-features-invalid.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/rvv-andes-required-features-invalid.c`
Negative required-feature checks for Andes vector intrinsics from `<andes_vector.h>`. It combines missing type-feature diagnostics (`bfloat16`, `float16`) with missing intrinsic-extension diagnostics (`xandesvbfhcvt`, `xandesvpackfph`). This guards compound feature requirements.
