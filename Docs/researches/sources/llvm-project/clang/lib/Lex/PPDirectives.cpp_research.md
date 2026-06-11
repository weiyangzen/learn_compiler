# Research: sources/llvm-project/clang/lib/Lex/PPDirectives.cpp

Source group: `group-004948-33764864a640`
Grouped report: `Docs/researches/groups/group-004948-33764864a640_research.md`

## `sources/llvm-project/clang/lib/Lex/PPDirectives.cpp`

Purpose: central implementation of preprocessor directive handling in `clang::Preprocessor`. It covers directive dispatch (`HandleDirective`), macro lifecycle (`#define`, `#undef`, visibility directives), conditional skipping, include/import/embed resolution, line markers, and C++ modules / ObjC import paths.

Important symbols/configuration:
- Allocation helpers: `AllocateMacroInfo`, `AllocateDefMacroDirective`, `AllocateUndefMacroDirective`, `AllocateVisibilityMacroDirective` use preprocessor bump allocation.
- Directive parsing helpers: `DiscardUntilEndOfDirective`, `ReadMacroName`, `CheckMacroName`, `CheckEndOfDirective`, `SuggestTypoedDirective`.
- Macro policy helpers: `shouldWarnOnMacroDef/Undef`, `isFeatureTestMacro`, `isLanguageDefinedBuiltin`, `isReservedCXXAttributeName`, `isConfigurationPattern`.
- Conditional engine hooks: `HandleIfDirective`, `HandleIfdefDirective`, `HandleElseDirective`, `HandleEndifDirective`, `HandleElifFamilyDirective`, `SkipExcludedConditionalBlock`.
- Include/import path: `LookupFile`, `HandleIncludeDirective`, `LookupHeaderIncludeOrImport`, `HandleHeaderIncludeOrImport`, `HandleIncludeNextDirective`, `HandleImportDirective`, `HandleCXXImportDirective`, `HandleCXXModuleDirective`, `HandleObjCImportDirective`.
- C23/C++23 `#embed`: `LexEmbedParameters`, `LookupEmbedFile`, `HandleEmbedDirective`, `HandleEmbedDirectiveImpl`.
- Mode/config switches heavily affect behavior: `LangOpts` (`C23`, `CPlusPlusModules`, `MicrosoftExt`, `AsmPreprocessor`, `ModulesLocalVisibility`, `TraditionalCPP`, `ObjC`, `CompilingPCH`), `PPOpts` (`SingleFileParseMode`, `SingleModuleParseMode`, `RetainExcludedConditionalBlocks`, `EmbedEntries`, `PCHThroughHeader`), and preamble/PCH state.

Dependencies and integration:
- Delegates `#if` expression semantics to `EvaluateDirectiveExpression` from `PPExpressions.cpp`.
- Uses lexer-stack services from `PPLexerChange.cpp` such as `EnterSourceFile`, `EnterTokenStream`, submodule entry/exit, and EOF-sensitive state.
- Integrates with `HeaderSearch`, `ModuleMap`, `ModuleLoader`, `SourceManager`, `FileManager`, `PPCallbacks`, `CodeCompletionHandler`, and macro directive chains.
- Emits parser-facing annotation tokens (`annot_module_begin`, `annot_header_unit`, `annot_module_include`, `annot_embed`) so downstream parsing can treat includes/imports/modules specially.

Risks / subtle behavior:
- `SkipExcludedConditionalBlock` is explicitly non-recursive and depends on cached skipped-range state staying stable; changes to recursion behavior would need structural rework.
- Many behaviors are mode-sensitive and can silently change parsing strategy: single-file/module parse, PCH-through-header skipping, module import translation, raw lexing in skipped conditionals, asm-preprocessor fallback.
- `#embed` has several fidelity-loss comments: `limit`, `offset`, `if_empty`, `prefix`, `suffix` are materialized as token streams / annotations, but AST/preprocessed fidelity is imperfect.
- Include/module logic is dense and has many “import vs textual include vs skip” branches; regressions here can affect visibility, duplicate inclusion, module ownership, and diagnostics.
- Portability diagnostics (`warnByDefaultOnWrongCase`, backslash separator fixes, typo correction) are heuristic and intentionally best-effort.

Study notes:
- `HandleDirective` is the main dispatch entry and best starting point.
- For include flow, follow: `HandleIncludeDirective` -> `HandleHeaderIncludeOrImport` -> `LookupHeaderIncludeOrImport` / `LookupFile` -> import/enter/skip decision.
- For conditionals, pair `HandleIf*` with `SkipExcludedConditionalBlock`; this is where directive-mode lexing, callback emission, and include-guard optimization meet.
- Macro definition parsing is split cleanly: name validation, parameter parsing, body token capture, then redefinition / reserved-name diagnostics.
