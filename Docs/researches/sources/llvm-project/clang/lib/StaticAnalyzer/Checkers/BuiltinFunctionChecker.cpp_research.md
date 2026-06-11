# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BuiltinFunctionChecker.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BuiltinFunctionChecker.cpp`
- Purpose: models selected Clang builtin functions and builtin-like standard-library wrappers so the analyzer can propagate values and overflow results symbolically.
- Important symbols/configuration: `BuiltinLikeStdFunctions` for `std::addressof`, `move`, `forward`, etc.; overflow helpers `getSufficientTypeForOverflowOp`, `getOverflowBuiltinResultType`, `handleOverflowBuiltin`, `checkOverflow`, `initStateAftetBuiltinOverflow`.
- Dependencies: Clang builtin IDs, analyzer call/state APIs, taint propagation, `CallDescriptionSet`.
- Integration role: `eval::Call` checker that handles arithmetic overflow builtins, value-forwarding builtins (`__builtin_expect`, `__builtin_assume_aligned`, etc.), and compile-time builtins (`__builtin_object_size`, `__builtin_constant_p`).
- Risks: overflow modeling depends on analyzer binary-op evaluation and widened bit-int types; compile-time-only builtins fall back to `UnknownVal` when constant evaluation fails, except `__builtin_constant_p` defaults to `0`.
- Study notes: overflow builtins bind both the boolean return value and the out-parameter result, and explicitly propagate taint from either arithmetic argument into the destination location.
