# Research: sources/llvm-project/clang-tools-extra/clangd/Protocol.cpp

## Purpose
`Protocol.cpp` implements JSON serialization, JSON parsing, debug printing, and compatibility adaptation for the LSP-facing data structures declared in `Protocol.h`. It is the wire-format boundary for clangd requests, responses, notifications, and clangd-specific LSP extensions.

## Important APIs/Data Structures
The file defines `fromJSON()` and `toJSON()` overloads for document identifiers, positions, ranges, diagnostics, workspace edits, commands, code actions, completion items, signature help, semantic tokens, hierarchy items, inlay hints, selection ranges, folding ranges, memory trees, AST dumps, and `SymbolID`.

`URIForFile` is implemented here through `canonicalize()`, `fromURI()`, URI parsing, and string rendering. `ClientCapabilities` parsing extracts only the capability fields clangd cares about, including completion support, diagnostics extensions, semantic tokens, offset encodings, progress, rename prepare, document changes, and inactive regions. Helper `mapOptOrNull()` allows optional or nullable protocol fields without treating absent/null properties as parse errors.

## Control Flow
Most parsing functions instantiate `llvm::json::ObjectMapper`, map required properties, and then map optional fields via `mapOptOrNull()` or `mapOptional()`. Serialization builds `llvm::json::Object` values with required fields first and conditionally inserts optional or extension fields.

Capability parsing walks nested objects manually because clangd does not model the full LSP capability schema. It probes `textDocument`, `workspace`, `window`, `general`, and `experimental`, and it preserves compatibility with deprecated `offsetEncoding` while logging migration warnings. `InitializeParams` intentionally avoids hard failure on individual malformed fields so server startup is tolerant.

Symbol and completion kind conversion performs range validation for incoming integer enums and adjusts unsupported kinds to fallback kinds. Semantic token serialization flattens each token into the five-integer LSP encoding and converts edit token counts into integer-array offsets. Hierarchy and inlay-hint serialization deliberately omits internal-only or unsupported extension values where LSP has no representation.

## Dependencies
The file depends on `Protocol.h`, `URI.h`, `support/Logger.h`, Clang index symbol kinds, and LLVM JSON, path, string, error, and raw stream utilities. It relies on `llvm::json::ObjectMapper`, `llvm::StringSwitch`, `llvm::printEscapedString`, and `llvm::formatv`-style debug output.

## Integration Points
`ClangdLSPServer` and transport code use these overloads to decode request parameters and encode responses/notifications. Completion rendering depends on `CompletionItem` serialization and capability fallback helpers. Diagnostics, code actions, workspace edits, semantic highlighting, hierarchy, inlay hints, selection ranges, file status, memory-tree reporting, and AST-dump extensions all cross the LSP boundary through this file.

## Risks
Protocol compatibility is the main risk. Optional/null handling differs from required-field parsing, so changing one field from strict to tolerant can affect clients. `ClientCapabilities` is hand-walked and may miss new standard locations or conflict with deprecated clangd extensions. Some extension data is intentionally not serialized, such as internal inlay-hint kinds or `SignatureHelp::argListStart`, so callers must not assume round-tripping.

There are also correctness hazards in enum fallback bounds, URI scheme acceptance, semantic-token flat-array sizing, and workspace edit variants. A notable local bug pattern is easy to introduce in equality or optional-field code because the structures are broad and many fields are conditionally emitted.

## Test/Build Signals
Relevant tests are protocol, completion, diagnostics, semantic-token, hierarchy, inlay-hint, and workspace-edit LSP tests. Build failures usually reveal drift between `Protocol.h` declarations and overload definitions, LLVM JSON API changes, Clang index enum changes, or missing serializers for new protocol structs. Regression tests should assert JSON shape, nullable optional parsing, capability negotiation, deprecated capability behavior, enum fallback, URI failures, semantic token encoding, and completion label-detail downgrading.
