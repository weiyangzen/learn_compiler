# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/APSIntTypeTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/APSIntTypeTest.cpp`
- Purpose: checks `BasicValueFactory::getAPSIntType` against target widths/signedness for fixed-point and integral builtin types.
- Important symbols: `clang::ento::BasicValueFactory`, `APSIntType`, and `ASTContext` target type handles such as `LongAccumTy`, `LongFractTy`, `SignedCharTy`, `LongTy`.
- Dependencies/integration: uses an empty AST just to obtain `ASTContext`/`TargetInfo`; validates analyzer numeric modeling.
- Risks/study notes: target-dependent widths come from `TargetInfo`, so the test checks relative agreement rather than hardcoded bit counts.
