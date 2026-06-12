# Research: sources/llvm-project/clang-tools-extra/clangd/Config.h

## Purpose
This header defines clangd's resolved per-file configuration model: the simple, feature-facing settings after user/project fragments have been parsed, compiled, filtered, and merged.

## Important APIs and Data Structures
`Config` exposes `current()` and `Key` for context lookup. Major nested settings cover `CompileFlags` edits, compilation database search, builtin header policy, index background/external/standard-library policy, diagnostics suppression/clang-tidy/include-cleaner behavior, style namespaces and header quoting filters, completion options, hover behavior, inlay hints, semantic token exclusions, and documentation comment format. Important enums include `BuiltinHeaderPolicy`, `BackgroundPolicy`, `IncludesPolicy`, `FastCheckPolicy`, `ArgumentListsPolicy`, `HeaderInsertionPolicy`, `CodePatternsPolicy`, `MacroFilterPolicy`, and `CommentFormatPolicy`. `ExternalIndexSpec` has a custom `DenseMapInfo`.

## Control Flow
`ConfigProvider` builds a fresh default `Config` and applies compiled fragments to mutate fields. Feature code later reads `Config::current()` and consults relevant sections. Compile-command handling invokes stored `CompileFlags.Edits` callbacks in sequence, while diagnostics/completion/style consumers read direct enum and collection fields.

## Dependencies
The header depends on clangd context support, LLVM function wrappers, hashing, string maps/sets, and standard function/optional/vector types. It deliberately uses simple vocabulary types and callbacks to avoid coupling resolved config to parsing syntax.

## Integration Points
`ConfigFragment.h` models the source syntax, `ConfigCompile.cpp` maps fragments into this resolved shape, and `ConfigProvider.cpp` supplies per-file configs. Many clangd subsystems consume individual sections: command mangling, background index, external index mounting, clang-tidy, include cleaner, code completion, hover, inlay hints, semantic tokens, and documentation rendering.

## Risks
Because `Config` is shared across many layers, adding fields can create layering pressure if they expose feature-specific complex types. Callback fields such as compile edits and header filters must be cheap and safe to copy/move through compiled fragments. Defaults are behaviorally significant; changing them changes clangd behavior even when no config is present. External index equality/hash must stay aligned with all fields.

## Test and Build Signals
Tests should cover default values, fragment compilation into each field, merge/override behavior across providers, context lookup, external index hashing/equality, and feature-level consumption of the resolved settings. Build failures may surface when adding config syntax without updating this semantic model or vice versa.
