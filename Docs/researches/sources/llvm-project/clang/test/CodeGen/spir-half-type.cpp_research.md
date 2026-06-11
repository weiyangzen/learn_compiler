# Research: sources/llvm-project/clang/test/CodeGen/spir-half-type.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/spir-half-type.cpp`
Purpose: checks that `_Float16` on `spir`/`spir64` lowers directly to LLVM `half` arithmetic and comparisons, not via `llvm.convert.to/from.fp16` intrinsics. `fcmp_const`, `fcmp`, `fadd`, `fsub`, `fmul`, and `fdiv` cover literal and variable comparisons plus basic ops. Risk is SPIR-specific half lowering asserting or routing through the wrong conversion path.
