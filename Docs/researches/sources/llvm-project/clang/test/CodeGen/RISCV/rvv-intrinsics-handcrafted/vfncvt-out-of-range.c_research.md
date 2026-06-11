# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfncvt-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfncvt-out-of-range.c`
Purpose: negative tests for narrowing conversion intrinsics with explicit RM. It covers float-to-int, int-to-float, unsigned variants, and float-to-float narrowing.

Important symbols/configuration: visible families include `vfncvt_x_f_w`, `vfncvt_xu_f_w`, `vfncvt_f_x_w`, `vfncvt_f_xu_w`, and `vfncvt_f_f_w`, all passed RM `5` where `[0, 4]` is valid. Types show narrowing from `vfloat64m2_t` or 64-bit integer vectors into `m1` 32-bit results.

Dependencies/integration role: validates a complex, suffix-expanded conversion family in the frontend. This is ABI-adjacent because these APIs encode widening/narrowing relationships in their type names and signatures.

Risks/study notes: this is one of the denser semantic suites because it crosses operation direction, signedness, and policy suffixes. It is a good reference for RVV narrowing conversion naming conventions.
