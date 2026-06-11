# Research: sources/llvm-project/clang/lib/Lex/PPMacroExpansion.cpp

Source group: `group-004949-6f617d5897ff`
Grouped report: `Docs/researches/groups/group-004949-6f617d5897ff_research.md`

## `sources/llvm-project/clang/lib/Lex/PPMacroExpansion.cpp`
Purpose: core macro-expansion engine for `Preprocessor`. It manages local and module macro history, parses function-like macro arguments, implements builtin macro expansion, and answers feature-query builtins such as `__has_*` and target predicates.

- Important symbols/configuration:
  - Macro history / modules: `getLocalMacroDirectiveHistory`, `appendMacroDirective`, `setLoadedMacroDirective`, `addModuleMacro`, `updateModuleMacroInfo`, `dumpMacroInfo`.
  - Expansion path: `HandleMacroExpandedIdentifier`, `ReadMacroCallArgumentList`, `EnterMacro`, `cacheMacroExpandedTokens`, `removeCachedMacroExpandedTokensOfLastLexer`.
  - Builtins: `RegisterBuiltinMacros`, `ExpandBuiltinMacro`, `ComputeDATE_TIME`, `HasFeature`, `HasExtension`, `EvaluateHasInclude*`, `EvaluateHasEmbed`, `EvaluateFeatureLikeBuiltinMacro`.
  - Config switches heavily used: `LangOptions` (`CPlusPlus`, `MicrosoftExt`, `C23`, `CPlusPlus20`, modules state), `PreprocessorOptions::SourceDateEpoch`, `Diagnostics`, `TargetInfo`, `PPCallbacks`.
- Dependencies:
  - Relies on `MacroInfo`, `MacroDirective`, `ModuleMacro`, `MacroArgs`, `HeaderSearch`, `ModuleMap`, `SourceManager`, `ExternalPreprocessorSource`, `CodeCompletionHandler`, LLVM ADTs.
  - Feature checks are table-driven via `clang/Basic/Features.def`; builtin-template detection pulls `BuiltinTemplates.inc`.
- Integration role:
  - This is the bridge between token lexing and actual macro semantics. It feeds diagnostics/callbacks, resolves module-visible macro ambiguity, and synthesizes tokens/locations for builtin results using `ScratchBuffer` and expansion locations.
  - `__has_include` / `__has_embed` route into header/embed lookup, so this file also influences module/header classification and conditional preprocessing.
- Risks:
  - Macro/module visibility is stateful and generation-based; stale `FullModuleMacroInfo` would misreport active or ambiguous macros.
  - `ReadMacroCallArgumentList` handles many corner cases: elided varargs, code completion, ignored commas, comments, nested parens. Regressions here can silently change preprocessing conformance.
  - `cacheMacroExpandedTokens` must repair `TokenLexer::Tokens` pointers after vector growth; pointer invalidation bugs would corrupt nested expansion state.
  - Builtins with filesystem/time dependence (`__DATE__`, `__TIME__`, `__TIMESTAMP__`, `__has_include`, `__has_embed`) affect reproducibility and are guarded partly by `SourceDateEpoch`.
- Study notes:
  - Follow `HandleIdentifier` in `Preprocessor.cpp` into `HandleMacroExpandedIdentifier` for the main expansion path.
  - The “fast path” is explicit: empty macro, single-token trivial expansion, otherwise `EnterMacro`.
  - The module-macro ambiguity logic is more about override graphs plus visibility than simple “latest definition wins”.
