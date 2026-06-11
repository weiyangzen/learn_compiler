# Research: sources/llvm-project/clang/lib/Sema/SemaSystemZ.cpp

Source group: `group-004980-c57574078c44`
Grouped report: `Docs/researches/groups/group-004980-c57574078c44_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaSystemZ.cpp`
Purpose: SystemZ target-specific semantic checks for builtin calls, mainly enforcing constant-immediate ranges required by backend instructions.

Important symbols/configuration:
- `SemaSystemZ::CheckSystemZBuiltinFunctionCall(unsigned BuiltinID, CallExpr *TheCall)` is the only substantive entry point.
- Special case: `SystemZ::BI__builtin_tabort` inspects arg 0 with `getIntegerConstantExpr` and diagnoses `err_systemz_invalid_tabort_code` when the constant is in `[0, 255)`. The condition is notable because it flags the range that the surrounding code comment does not explain.
- The large `switch` maps builtin IDs to immediate-argument constraints:
  - `(arg index i, lower l, upper u)` ranges for many `__builtin_s390_*` intrinsics.
  - `vfisb` / `vfidb` are handled as two separate immediate checks using `BuiltinConstantArgRange` on args 1 and 2.
- Default return is `false`, meaning “no error emitted” for unhandled builtins.

Dependencies:
- Uses `clang/Basic/TargetBuiltins.h` for `SystemZ::BI_*` builtin IDs.
- Uses generic Sema builtin helpers such as `SemaRef.BuiltinConstantArgRange`.
- Constant folding relies on `Expr::getIntegerConstantExpr` and `llvm::APSInt`.

Integration role:
- Acts as the target hook that validates frontend builtin arguments before IR/codegen.
- Encodes ISA-specific immediate-width constraints close to semantic analysis, preventing impossible encodings from reaching later stages.
- The builtin ID to range table is effectively part of Clang’s SystemZ intrinsic ABI contract.

Risks:
- The range table is manual and repetitive; missing new builtins or wrong `(index, min, max)` values would silently weaken or misapply validation.
- The `tabort` check is easy to misread: it diagnoses when the constant is between 0 and 255, which is unusual for an “invalid code” check and deserves verification against intended instruction semantics.
- Only constant immediates are checked; non-constant expressions defer to generic builtin behavior and may produce later diagnostics instead of early target-specific ones.

Study notes:
- This file is small but backend-critical: every case in the `switch` corresponds to an instruction encoding restriction.
- The pattern is straightforward: determine which operand is an immediate, then delegate to `BuiltinConstantArgRange`.
- If researching regressions, compare this table against builtin definitions and SystemZ instruction operand constraints first.
