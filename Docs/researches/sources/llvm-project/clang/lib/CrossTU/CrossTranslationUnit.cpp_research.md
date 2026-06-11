# Research: sources/llvm-project/clang/lib/CrossTU/CrossTranslationUnit.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CrossTU/CrossTranslationUnit.cpp`
- Purpose: implements Cross Translation Unit import support: index parsing, invocation-list parsing, AST loading from dumps or source, target/language compatibility checks, AST importing, caching, and diagnostic emission.
- Important symbols: `IndexErrorCategory` and `IndexError` bridge old-style error codes to human-readable messages; `parseCrossTUIndex()` and `parseInvocationList()` parse the two external file formats; `CrossTranslationUnitContext::getCrossTUDefinitionImpl()` drives lookup, AST loading, triple/lang validation, and import; nested `ASTUnitStorage` caches ASTs by file and lookup name and enforces load thresholds; nested `ASTLoader` loads `.ast` dumps or reconstructs ASTs from compilation command lines.
- Dependencies: `ASTImporter`, `ASTUnit`, `CompilerInstance`, diagnostics, driver AST creation, `USRGeneration`, LLVM YAML parser, `IOSandbox`, `ManagedStatic`, `Statistic`, `TargetParser::Triple`.
- Integration role: central CTU runtime used by analyses/checkers to resolve out-of-TU function or variable definitions into the current AST context. It also emits user-facing diagnostics for missing indexes, incompatible targets/languages, ambiguous invocation lists, and threshold limits.
- Risks: many failure modes are expected and intentionally downgraded to warnings or remarks. Compatibility is narrow: only same-language and same C++ dialect CTU is accepted in visible code. Caches and importer shared state are mutable and long-lived; incorrect reuse could mask import errors. `loadFromSource()` explicitly disables the sandbox while running the driver.
- Study notes: read in this order: index parsing helpers, `getCrossTUDefinitionImpl()`, `ASTUnitStorage`, then `ASTLoader`. The many `STATISTIC`s give a good map of expected operational issues.
