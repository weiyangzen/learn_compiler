# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-capture.cpp

Source group: `group-005070-771707a6b92c`
Grouped report: `Docs/researches/groups/group-005070-771707a6b92c_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-capture.cpp`
- Purpose: exhaustive CIR/FileCheck coverage for `#pragma acc atomic capture`, validating how Clang lowers read-before-write and write-before-read capture forms, both statement and block forms.
- Important symbols/configuration: `HasOps` supplies conversion and overloaded increment hooks; `use(int, int, float, HasOps)` exercises post/pre inc/dec, compound assignment, plain assignment, `if (...)` guarded capture, float-int casts, and user-defined conversion calls. The `RUN:` line drives `clang_cc1 -fopenacc -emit-cir -fclangir`.
- Dependencies: depends on OpenACC pragma parsing, CIR ops (`cir.alloca/load/store/cast/inc/dec/add/sub/mul/div/cmp`), OpenACC CIR ops (`acc.atomic.capture/read/update/write/yield`), and MLIR bridge ops like `builtin.unrealized_conversion_cast`.
- Integration role: this is a lowering contract test for CIR OpenACC atomic capture regions, especially operation ordering inside `acc.atomic.capture` and recipe block argument handling (`^bb0(%x_var)`).
- Risks: very brittle to formatting/op ordering changes; mixes semantic cases with exact SSA sequencing; user-defined conversions/calls inside atomic regions are only checked structurally, not for legality or side-effect restrictions.
- Study notes: the core distinction is whether the generated `acc.atomic.read` appears before or after `acc.atomic.update`; plain assignments may become `acc.atomic.write`, while arithmetic forms become `acc.atomic.update` blocks yielding the replacement value.
