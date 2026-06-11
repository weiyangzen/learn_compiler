# Research: sources/llvm-project/clang/lib/Lex/Preprocessor.cpp

Source group: `group-004949-6f617d5897ff`
Grouped report: `Docs/researches/groups/group-004949-6f617d5897ff_research.md`

## `sources/llvm-project/clang/lib/Lex/Preprocessor.cpp`
Purpose: primary `Preprocessor` construction, initialization, token lexing front door, code-completion plumbing, module contextual-keyword handling, scratch-token creation, safe-buffer opt-out tracking, and preprocessing-record setup.

- Important symbols/configuration:
  - Lifecycle: constructor, destructor, `Initialize`, `InitializeForModelFile`, `FinalizeForModelFile`, `EnterMainSourceFile`, `EndSourceFile`.
  - Lexing front door: `HandleIdentifier`, `Lex`, `LexTokensUntilEOF`, `LexHeaderName`, `peekNextPPToken`, `LookUpIdentifierInfo`.
  - Module/C++20 logic: `HandleModuleContextualKeyword`, `HandleModuleName`, `LexModuleNameContinue`, `CollectPPImportSuffix`, `EnterModuleSuffixTokenStream`, `makeModuleVisible`.
  - Utility/state: `CreateString`, `SplitToken`, `FinishLexStringLiteral`, `parseSimpleIntegerLiteral`, `createPreprocessingRecord`, safe-buffer opt-out APIs, checkpointing, stats/memory reporting.
  - Constructor config touches many flags: comment retention, macro expansion enablement, pragma enablement, incremental processing, PCH-through-header / `hdrstop`, preamble recording, max tokens.
- Dependencies:
  - Central dependency hub: `HeaderSearch`, `SourceManager`, `ModuleLoader`, `ExternalPreprocessorSource`, `ScratchBuffer`, `Pragma` system, `MacroInfo`/`MacroArgs`, `PreprocessingRecord`, code completion.
- Integration role:
  - This is the coordinator joining lexers, macro expansion, pragmas, modules, callbacks, scratch storage, diagnostics, and external sources.
  - `HandleIdentifier` is the key decision point: update stale identifiers, diagnose poisoning, expand macros, warn on future keywords/extensions, and detect C++20 `import`/`module` directives.
  - `EnterMainSourceFile` wires together main file, predefines buffer, PCH-through-header, `hdrstop`, and no-trivial-directive tracing.
- Risks:
  - Lexing is reentrant; `LexLevel`, deferred lexer destruction, reinjected tokens, and callback timing are all delicate.
  - Module contextual-keyword recognition depends on physical line starts and lookahead token shape; mistakes here change whether tokens are treated as directives or ordinary identifiers.
  - `SetCodeCompletionPoint` rewrites file contents by inserting a NUL byte, so offsets and preamble interactions must stay exact.
  - Safe-buffer opt-out regions are tracked separately for local and loaded sources; serialization/deserialization mismatches would misclassify warnings.
- Study notes:
  - Start with constructor + `Initialize`, then `HandleIdentifier`, then `Lex`; that gives the control-flow skeleton.
  - `CreateString` and `ScratchBuffer` are foundational for synthetic tokens produced all over the lexer/preprocessor stack.
  - `NoTrivialPPDirectiveTracer` is specifically for module diagnostics quality, not general tracing.
