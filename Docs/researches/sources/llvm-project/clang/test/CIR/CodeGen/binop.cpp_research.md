# Research: sources/llvm-project/clang/test/CIR/CodeGen/binop.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/binop.cpp`
- Purpose: broad C++ binary-operator lowering coverage for arithmetic, bitwise, shift, logical-short-circuit, and comparison-driven boolean expressions.
- Important symbols/config: `b0`, `testFloatingPointBinOps`, `signed_shift`, `unsigned_shift`, `zext_shift_example`, `sext_shift_example`, `long_shift_example`, `b1`, `b3`. CIR checks opcode selection (`cir.mul/div/rem/add/sub/and/xor/or`, `cir.shift`, `cir.ternary`, `cir.cmp`) and integral extension before shifts.
- Dependencies/integration: ties CIR integer signedness to LLVM `ashr` vs `lshr`, small-type promotions to `zext`/`sext`, and short-circuit lowering to CFG+phi in LLVM. Also exercises C++ name mangling in all labels.
- Risks/study notes: best study file for how CIR preserves source-level type intent while LLVM normalizes to integer widths and branch-based short-circuit control flow. The `long long` shift case is especially ABI-relevant because LLVM widens the shift count to the data width.
