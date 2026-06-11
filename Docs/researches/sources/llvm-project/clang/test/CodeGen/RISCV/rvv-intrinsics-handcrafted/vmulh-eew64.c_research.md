# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh-eew64.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh-eew64.c`
Purpose: same 64-bit `vmulh` coverage as above, but for explicit non-overloaded builtin names. Important symbols/config: uses `__riscv_vmulh_{vv,vx}_i64m*_m?`; FileCheck expects the same `llvm.riscv.vmulh*` and masked forms as the overloaded test. Dependencies/integration: verifies that the named builtin API and overloaded API converge on identical LLVM IR. Risks/study notes: duplication is intentional to cover both header entry points; drift between the two files would likely indicate a header-generation bug.
