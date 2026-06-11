# Research: sources/llvm-project/clang/lib/Sema/SemaHexagon.cpp

Source group: `group-004972-a37ee33b5197`
Grouped report: `Docs/researches/groups/group-004972-a37ee33b5197_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaHexagon.cpp`
- Purpose: small Hexagon-specific semantic checker for builtin calls. It enforces constant-immediate range and alignment constraints on selected target intrinsics.
- Important symbols/configuration: `SemaHexagon` derives from `SemaBase`; `CheckHexagonBuiltinArgument` is the real implementation; `CheckHexagonBuiltinFunctionCall` is a thin forwarder used by the generic builtin-call path.
- Core design: a local static table maps `BuiltinID` to up to two `ArgInfo` entries containing operand index, signedness, bit width, and required alignment shift. On first use the table is sorted by `BuiltinID`, then `llvm::partition_point` performs lookup.
- Validation behavior: for each constrained operand it computes `[Min, Max]` from signedness/bit width; if `Align` is nonzero it scales range by `1 << Align` and also requires the argument be a multiple of that alignment using `SemaRef.BuiltinConstantArgRange` and `BuiltinConstantArgMultiple`.
- Dependencies/integration: depends on `clang/Basic/TargetBuiltins.h` for `Hexagon::BI_*` IDs, generic `Sema` constant-argument helpers, and LLVM ADT algorithms. It is narrowly integrated into Clang’s target-specific builtin semantic dispatch.
- Risks: the builtin metadata table is manually maintained and easy to desynchronize from actual intrinsic definitions; range math uses `int32_t` and left shifts on small widths, which is fine for current entries but worth watching if larger immediates are added; runtime sorting of a mutable static table is simple but assumes single canonical initialization path.
- Study notes: this file is mostly data plus a generic checker. When debugging a Hexagon builtin diagnostic, inspect the `Infos[]` row for that builtin first, then follow how `OpNum`, `BitWidth`, and `Align` translate into the two generic `Sema` checks.
