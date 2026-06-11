# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xcvalu-c-api.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-xcvalu-c-api.c`
- Purpose: validates Core-V ALU extension C API wrappers on RV32.
- Important symbols/config: includes `<riscv_corev_alu.h>`; covers comparisons (`sle`, `sleu`), min/max, sign/zero extension helpers, clipping, and add/sub shift-immediate family (`addN`, `addRN`, etc.).
- Dependencies: `+xcvalu`; checks show a mix of generic IR (`icmp`, `llvm.smin/umin/smax/umax`, casts) and custom `llvm.riscv.cv.alu.*` intrinsics.
- Integration role: ensures the public header API selects either generic IR patterns or vendor intrinsics appropriately.
- Risks: some checks include redundant-looking conversions because wrappers preserve typed API signatures; optimization-level changes could alter them.
- Study notes: clip/add/sub operations use custom LLVM intrinsics, while comparisons/min/max/extends fold to generic IR.
