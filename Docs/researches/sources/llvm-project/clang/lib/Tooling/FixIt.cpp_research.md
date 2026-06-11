# Research: sources/llvm-project/clang/lib/Tooling/FixIt.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/FixIt.cpp`
Very small utility implementation: `fixit::internal::getText` delegates to `Lexer::getSourceText` for a `CharSourceRange` in an `ASTContext`. Its only real dependencies are AST context, source manager, language options, and lexer text extraction. Integration role is helper support for higher-level FixIt utilities rather than standalone behavior. Risk is minimal but inherited from `Lexer::getSourceText`: macro expansions, invalid ranges, or spelling/expansion-location subtleties are not handled here.
