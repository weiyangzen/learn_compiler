# Research: sources/llvm-project/clang/include/clang/Format/Format.h

Source group: `group-004802-ff930e1cdc4a`
Grouped report: `Docs/researches/groups/group-004802-ff930e1cdc4a_research.md`

## `sources/llvm-project/clang/include/clang/Format/Format.h`
- Purpose: public configuration and entrypoint header for `clang::format`. It defines the full `FormatStyle` schema, style parsing/serialization, predefined styles, language guessing, and edit-producing APIs such as `reformat`, `sortIncludes`, `cleanup`, `fixNamespaceEndComments`, and `sortUsingDeclarations`.
- Important symbols/configuration: `ParseError` and its `std::error_code` bridge; the very large `FormatStyle` struct; nested style records such as `AlignConsecutiveStyle`, `TrailingCommentsAlignmentStyle`, `ShortFunctionStyle`, `BreakBinaryOperationsOptions`, `PackArgumentsStyle`, `PackParametersStyle`, `RawStringFormat`; per-language support via `LanguageKind` and `FormatStyleSet`; config loading via `parseConfiguration`, `getStyle`, `configurationAsText`; standard presets via `getLLVMStyle`, `getGoogleStyle`, etc.
- Dependencies: formatting is tightly coupled to Clang lexer/parser concepts (`LangOptions`, `tok::TokenKind`), edit transport (`tooling::Replacements`, `tooling::Range`), include sorting (`IncludeStyle`), diagnostics/source mapping (`llvm::SourceMgr`), and VFS-backed config discovery (`llvm::vfs::FileSystem`).
- Integration role: this is the stable frontend-facing contract for `clang-format` and formatting-aware tooling. Most downstream code interacts with this header rather than formatter internals.
- Risks: `FormatStyle` is extremely wide and versioned; the hand-maintained `operator==` is a change hazard because any new field must be added consistently. Several options explicitly permit semantic rewrites (`InsertBraces`, `RemoveBracesLLVM`, `RemoveParentheses`, `RemoveSemicolon`, `EnumTrailingComma`, qualifier reordering), so callers should not treat all formatting as syntax-preserving. `FormatStyleSet` has non-obvious lifetime semantics documented in comments.
- Study notes: the practical API surface is smaller than the struct size suggests. Start with `getStyle`/`parseConfiguration`, then `reformat`/`cleanupAroundReplacements`, then look at language- and token-sensitive options that affect parser behavior (`Macros`, `TypeNames`, `TemplateNames`, raw-string handling).
