# Research: sources/llvm-project/clang/test/AST/ast-dump-invalid.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-invalid.cpp`
- Purpose: broader recovery-AST suite for malformed constructs under C++11 with MS extensions enabled.
- Important symbols/configuration: covers an unclosed `CXXUnresolvedConstructExpr`, invalid `if` condition lowered to `RecoveryExpr`, invalid parameter types in member declarations/definitions, and an invalid alias template declaration. Checks assert preserved subtree shape and `invalid` markings.
- Integration/risk/study notes: useful for studying Clang’s error-recovery strategy: retain as much AST shape as possible while swapping in recovery nodes or fallback types. Risk is parser recovery changing subtree boundaries or fallback typing.
