# Research: sources/llvm-project/clang/include/clang/Parse/ParseAST.h

Source group: `group-004807-2c1428859d87`
Grouped report: `Docs/researches/groups/group-004807-2c1428859d87_research.md`

## `sources/llvm-project/clang/include/clang/Parse/ParseAST.h`

Purpose: exposes the top-level parser entry points for building a translation unit AST.

Important symbols:
- `void ParseAST(Preprocessor &pp, ASTConsumer *C, ASTContext &Ctx, bool PrintStats = false, TranslationUnitKind TUKind = TU_Complete, CodeCompleteConsumer *CompletionConsumer = nullptr, bool SkipFunctionBodies = false);`
- `void ParseAST(Sema &S, bool PrintStats = false, bool SkipFunctionBodies = false);`

Dependencies:
- `clang/Basic/LangOptions.h` for `TranslationUnitKind`.
- Forward declarations for `Preprocessor`, `ASTConsumer`, `ASTContext`, `CodeCompleteConsumer`, `Sema`.

Integration role:
- Public parse-layer API used by Clang front-end orchestration.
- One overload constructs parsing around lower-level components (`Preprocessor`, `ASTConsumer`, `ASTContext`), while the other assumes a prebuilt `Sema`.
- `SkipFunctionBodies` supports fast partial parsing workflows such as indexing.
- `CompletionConsumer` hooks parsing into code-completion flows.

Risks:
- Boolean-heavy API surface is easy to misuse and obscures call-site intent.
- `ASTConsumer *C` is nullable at the type level; correct null-handling depends on implementation not shown here.
- Behavior differences between overloads are not documented in detail here; callers must understand setup expectations around `Sema` vs raw parser components.

Study notes:
- This header is the parser module’s main external boundary.
- To understand control flow, inspect the corresponding implementation and how it drives parser, sema, and consumer callbacks through the translation unit lifecycle.
