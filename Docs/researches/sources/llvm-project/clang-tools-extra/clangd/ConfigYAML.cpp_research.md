# Research: sources/llvm-project/clang-tools-extra/clangd/ConfigYAML.cpp

## Purpose
Parses clangd YAML configuration documents into `config::Fragment` objects while emitting recoverable warnings and hard errors through LLVM `SourceMgr`.

## Important APIs and Data Structures
The internal `Parser` maps YAML `Node` trees into `Fragment` blocks: `If`, `CompileFlags`, `Index`, `Style`, `Diagnostics`, `Completion`, `Hover`, `InlayHints`, `SemanticTokens`, and `Documentation`. `DictParser` handles mapping keys, duplicate detection, unknown-key warnings, and spelling suggestions via `bestGuess()`. Helpers parse scalars, scalar lists, booleans, and unsigned integers as `Located<T>` values with source ranges.

## Control Flow
`Fragment::parseYAML()` creates a memory buffer and `SourceMgr`, installs the diagnostic callback, iterates each YAML document, constructs a `Fragment`, records source metadata, and invokes `Parser::parse()`. Parsed fragments are returned only if YAML parsing and semantic validation did not hit a hard error.

## Dependencies
Uses `ConfigFragment.h`, clangd logging, LLVM YAML parser, memory buffers, `SmallSet`, `SmallString`, and `SourceMgr`.

## Integration Points
Feeds the config compiler and provider layer. The field names here are the user-visible clangd config schema, so downstream `ConfigCompile` logic depends on these fragment fields being populated accurately.

## Risks
Schema drift is the main risk: adding config fields elsewhere without parser support makes settings invisible. Unknown-key warnings are recoverable, but duplicate keys are ignored after the first value. `External` accepts either a mapping or scalar `None`, so type mistakes need precise diagnostics.

## Test and Build Signals
Tests should validate each supported key, duplicate-key warnings, typo suggestions, multi-document YAML, scalar/list equivalence, bad type recovery, and hard-error exclusion from the returned fragment vector.
