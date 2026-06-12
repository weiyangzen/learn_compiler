# Research: sources/llvm-project/clang-tools-extra/clangd/ConfigFragment.h

## Purpose
This header defines the parsed, source-oriented representation of clangd configuration fragments. It models what users write in YAML or provide via LSP before semantic validation and conversion into resolved `Config`.

## Important APIs and Data Structures
`Located<T>` wraps a value with an optional source range for diagnostics. `Fragment` provides `parseYAML()` and `compile()`, stores `SourceInfo`, and contains blocks `If`, `CompileFlags`, `Index`, `Diagnostics`, `Style`, `Completion`, `Hover`, `InlayHints`, `SemanticTokens`, and `Documentation`. Nested structures model source syntax including compile command edits, compilation database choice, external index file/server/none, diagnostic suppressions, include cleaner options, clang-tidy checks/options, header style regexes, completion policies, hover limits, inlay categories, semantic token exclusions, and comment format.

## Control Flow
Config text is parsed into one or more `Fragment` values, preserving source manager, fragment location, directory, trust flag, and per-field source ranges. Providers then move each fragment into `compile()`, which validates and produces a compiled fragment. At runtime compiled fragments are filtered by `If` conditions and applied to a resolved `Config`.

## Dependencies
The header depends on resolved `Config` enums, `ConfigProvider` compiled-fragment types, LLVM source-manager locations, and standard optional/string/vector containers.

## Integration Points
`ConfigYAML.cpp` parses YAML into this structure, `ConfigCompile.cpp` consumes it, and documentation for clangd config must stay aligned with these fields. Any new config option must be added here, parsed from YAML, added semantically to `Config.h`, compiled in `ConfigCompile.cpp`, used by the target feature, and documented externally.

## Risks
This is a syntax contract, so field names and optionality affect backward compatibility. Source ranges must be preserved for useful diagnostics. Some values are strings here even when they map to enums later, so invalid values are not rejected until compilation. Trust and directory metadata are not user syntax but critically affect security-sensitive options and relative path resolution.

## Test and Build Signals
Tests should cover YAML parsing into each block, multiple `---` fragments, source-range diagnostics, trusted vs untrusted source info, relative path directory association, and compile-time handling of every optional field. Build failures generally indicate mismatches among parser, fragment model, resolved config, and compiler.
