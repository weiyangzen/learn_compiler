# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpShared.cpp

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpShared.cpp`
Implements one shared helper, `collectNonNullArgs`, for turning `[[nonnull]]`/`NonNullAttr` metadata into a runtime `BitVector` over actual call arguments. Empty `nonnull` argument lists mean “all args”; explicit indices are bounds-checked against `Args.size()`.

Dependencies are minimal: `FunctionDecl`, `Expr`, `NonNullAttr`, and `llvm::BitVector`. Integration role: likely used by builtin or call-validation code to apply attribute-driven pointer checks uniformly.

Risk/study note: the function asserts `F->hasAttr<NonNullAttr>()`, so callers must prefilter correctly. It intentionally ignores out-of-range attribute indices rather than diagnosing them here.
