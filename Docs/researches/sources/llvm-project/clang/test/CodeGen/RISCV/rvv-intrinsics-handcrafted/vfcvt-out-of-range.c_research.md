# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfcvt-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfcvt-out-of-range.c`
Purpose: negative tests for floating-point/integer conversion intrinsics with explicit RM operands. It covers both signed/unsigned and int-to-float / float-to-int directions, plus all visible policy variants.

Important symbols/configuration: tested families include `vfcvt_x_f`, `vfcvt_xu_f`, `vfcvt_f_x`, and `vfcvt_f_xu`, always with bad RM `5` against valid `[0, 4]`. Representative types are `vfloat32m1_t`, `vint32m1_t`, and `vuint32m1_t`.

Dependencies/integration role: validates semantic checking across a broad conversion surface in `<riscv_vector.h>`. Because conversions are often overloaded and policy-expanded, this file helps ensure uniform RM handling.

Risks/study notes: the file is long because it crosses operation direction with suffix policies. It is a useful index of the naming scheme for conversion intrinsics.
