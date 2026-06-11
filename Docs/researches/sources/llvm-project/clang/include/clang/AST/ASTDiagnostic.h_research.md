# Research: sources/llvm-project/clang/include/clang/AST/ASTDiagnostic.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTDiagnostic.h`
- Purpose: declares AST-specific diagnostic formatting helpers.
- Important symbols: `FormatASTNodeDiagnosticArgument`, `desugarForDiagnostic`, `FormatUTFCodeUnitAsCodepoint`.
- Dependencies: `clang/AST/Type.h`, `clang/Basic/Diagnostic.h`, `clang/Basic/DiagnosticAST.h`.
- Integration role: lets the diagnostics engine print AST entities meaningfully, especially `QualType` and other AST-backed argument kinds, using an `ASTContext` cookie.
- Visible risks: formatting depends on external caller setup (`SetArgToStringFn` cookie); incorrect cookie/type pairing would break diagnostic rendering.
- Study notes: `desugarForDiagnostic` is the key “pretty but informative” hook, deciding when to show an `aka`-style desugared type.
