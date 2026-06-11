# Research: sources/llvm-project/clang/lib/Lex/Pragma.cpp

Source group: `group-004949-6f617d5897ff`
Grouped report: `Docs/researches/groups/group-004949-6f617d5897ff_research.md`

## `sources/llvm-project/clang/lib/Lex/Pragma.cpp`
Purpose: pragma dispatch/registration layer plus implementations of many builtin pragma handlers, including `_Pragma` / `__pragma` expansion support, diagnostic pragmas, module pragmas, macro stack pragmas, and various Clang/MSVC/GCC extensions.

- Important symbols/configuration:
  - Registry/dispatch: `PragmaHandler`, `PragmaNamespace`, `Preprocessor::HandlePragmaDirective`, `AddPragmaHandler`, `RemovePragmaHandler`, `RegisterBuiltinPragmas`, `IgnorePragmas`.
  - Inline pragma operators: `Handle_Pragma`, `prepare_PragmaString`, `HandleMicrosoft__pragma`, backed by `TokenCollector`.
  - High-impact handlers: `HandlePragmaOnce`, `HandlePragmaPoison`, `HandlePragmaSystemHeader`, `HandlePragmaDependency`, `HandlePragmaPushMacro`, `HandlePragmaPopMacro`, `HandlePragmaIncludeAlias`, `HandlePragmaModuleBuild`, `HandlePragmaHdrstop`.
  - Config gating: `LangOpts.MicrosoftExt`, `PragmasEnabled`, `PreprocessorOptions::DisablePragmaDebugCrash`, PCH / hdrstop state, module language options.
- Dependencies:
  - Uses `HeaderSearch`, `ModuleLoader`, `ModuleMap`, `PPCallbacks`, `Diagnostics`, `SourceManager`, `Lexer`, `LiteralSupport`, `MacroInfo`, and token utilities.
  - Plugin integration is via `PragmaHandlerRegistry`.
- Integration role:
  - Central hook point from `#pragma`, `_Pragma`, and `__pragma` into preprocessor state mutation.
  - Affects include semantics (`once`, `include_alias`, `dependency`), diagnostics mappings (`diagnostic`, `warning`), module visibility/build state, macro definition state (`push_macro`/`pop_macro`), and source classification (`system_header`).
  - `_Pragma` handling is careful to validate early during macro-arg pre-expansion but defer execution by reinjecting tokens.
- Risks:
  - Several handlers mutate global preprocessor state; malformed recovery must avoid leaving the lexer in inconsistent directive mode.
  - `push_macro` / `pop_macro` reuses `MacroInfo*` snapshots and appends undef/def directives; misuse can affect unused-macro warnings and macro-history ordering.
  - Module build scanning in `HandlePragmaModuleBuild` raw-lexes the underlying buffer and manually tracks nesting; directive-shape assumptions here are brittle.
  - Debug pragmas intentionally expose crash/assert/trap paths; safe only under explicit opt-in controls.
- Study notes:
  - `RegisterBuiltinPragmas` is the canonical inventory of supported pragmas and namespaces.
  - `_Pragma` and `__pragma` are worth reading first; they explain how pragma text becomes a synthetic lexer/token stream.
  - Many handlers only parse and notify callbacks; some actually alter `HeaderInfo`, diagnostics mappings, or submodule state.
