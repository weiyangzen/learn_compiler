# Research: sources/llvm-project/clang/lib/AST/FormatStringParsing.h

Source group: `group-004832-e78fde4d06ff`
Grouped report: `Docs/researches/groups/group-004832-e78fde4d06ff_research.md`

## `sources/llvm-project/clang/lib/AST/FormatStringParsing.h`
- Purpose: declares the shared parsing API and a small utility template used by format-string parsers.
- Important symbols: `UpdateOnReturn<T>`, parser function declarations, and `SpecifierResult<T>`.
- Dependencies: includes `ASTContext`, `FormatString.h`, `Type.h`, and forward-declares `LangOptions`; the API is in `clang::analyze_format_string`.
- Integration role: this header is the boundary between concrete parsers and the reusable parsing helpers implemented in `FormatString.cpp`; `UpdateOnReturn` provides RAII pointer rollback/commit semantics for parsing cursors.
- Risks: `SpecifierResult::getValue()` has a non-const overload returning `const T &`, which is slightly unusual but still read-only; correctness of parser cursor updates depends on callers understanding `UpdateOnReturn` lifetime behavior.
- Study notes: the header is lightweight; the main thing to remember is that `SpecifierResult` models three states separately: stop, has parsed value, and empty/no-value.
