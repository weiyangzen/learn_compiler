# Research: sources/llvm-project/clang/lib/Format/SortJavaScriptImports.cpp

Source group: `group-004911-3b0fdb65c178`
Grouped report: `Docs/researches/groups/group-004911-3b0fdb65c178_research.md`

## `sources/llvm-project/clang/lib/Format/SortJavaScriptImports.cpp`
- Purpose: token-based sorter/merger for JavaScript/TypeScript ES6 `import`/`export` statements, including symbol sorting inside braces and grouping by module-reference category.
- Important symbols:
  - `JsImportedSymbol`: imported/exported symbol plus alias and source range; `operator==` ignores source position so merged/sorted symbols compare by meaning.
  - `JsModuleReference`: normalized model of one import/export statement, including `IsExport`, `IsTypeOnly`, `Category`, `URL`, `Prefix`, `DefaultImport`, symbol list, and source range boundaries for splicing.
  - `operator<` for `JsModuleReference`: stable ordering by export/import, category, URL, and wildcard prefix shape; side-effect imports and aliases intentionally compare equal to preserve relative order.
  - `JavaScriptImportSorter`: `TokenAnalyzer` subclass implementing parse, sort, merge, and rewrite.
  - `parseModuleReference`, `parseModuleBindings`, `parseStarBinding`, `parseNamedBindings`: small recursive-descent parser over already tokenized lines.
  - `sortModuleReferences`, `mergeModuleReferences`, `appendReference`: transform normalized references back into source text.
  - `sortJavaScriptImports`: public wrapper creating an `Environment` and running the analyzer.
- Dependencies and assumptions:
  - Relies on `TokenAnalyzer` infrastructure, `AnnotatedLine` boundaries, `AdditionalKeywords` (`import`, `from`, `as`, `type`), and raw file buffer access through `SourceManager`.
  - Assumes import/export blocks are line-oriented enough to parse from `AnnotatedLine` starts.
  - Uses stable sorting to preserve ordering-sensitive constructs such as side-effect imports.
- Integration role: one specialized clang-format transform for JS/TS-like languages. It only emits replacements when at least one import line is in the affected ranges.
- Risks:
  - Parsing is intentionally narrow and token-sequence based; unsupported syntax variations will cause the sorter to stop rather than partially recover.
  - `mergeModuleReferences` merges only named imports with matching URL/export/type-only state; default imports, namespace imports, and side-effect imports are excluded.
  - The rewrite explicitly pads trailing spaces to avoid shrinking source length because downstream range recalculation is missing; this is a correctness workaround that couples behavior to later formatting cleanup.
  - `FormattingOff` handling splits sort regions, so behavior depends on exact placement of `clang-format off/on` comments.
- Study notes:
  - The best reading order is `parseModuleReferences` -> `parseModuleReference` -> `sortModuleReferences` -> `appendReference`.
  - `SymbolsStart`/`SymbolsEnd` are key: they let the code rebuild only the brace contents while preserving untouched surrounding text/comments.
  - The code handles both JS imports and TS-style `import X = A.B;` aliases.
