# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/DirectX.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/DirectX.cpp`
- Purpose: lowers DirectX-specific Clang builtins into LLVM IR inside `CodeGenFunction::EmitDirectXBuiltinExpr`.
- Important symbols: only `DirectX::BI__builtin_dx_dot2add` is handled here. It evaluates vector operands `A`/`B` and accumulator `Acc`, extracts lanes 0 and 1 with `CreateExtractElement`, then emits `llvm::Intrinsic::dx_dot2add`.
- Dependencies: `CodeGenFunction` expression emission (`EmitScalarExpr`), LLVM IR builder APIs, and `clang/Basic/TargetBuiltins.h` for builtin IDs.
- Integration role: this is a target hook used after semantic checking; it converts a frontend builtin call into a named intrinsic call (`"dx.dot2add"`), preserving the accumulator type as the intrinsic return type.
- Risks: the code assumes `A` and `B` are at least 2-lane vectors and that `Acc->getType()` is the correct intrinsic return type; unsupported DirectX builtins fall through to `nullptr`, so dispatch coverage depends on callers and Sema.
- Study notes: this file is minimal and shows the basic target-builtin pattern in Clang CodeGen: evaluate args, normalize shape, then call a target intrinsic.
