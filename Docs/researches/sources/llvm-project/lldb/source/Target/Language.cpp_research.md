# Research: sources/llvm-project/lldb/source/Target/Language.cpp

## Purpose
Implements language plugin discovery, language settings, language-name normalization, language-family predicates, type scavenging, formatter hooks, exception-description defaults, and DWARF source-language conversion.

## Important APIs/data structures
A leaked global `LanguagesMap` caches `Language` plugin instances by `LanguageType`, guarded by a leaked global mutex. `LanguageProperties` exposes generated target settings. `language_names` maps canonical and synonym strings to `LanguageType`. `SourceLanguage` stores DWARF language name/version.

## Control flow
`FindPlugin` checks the cache then tries language create callbacks. `ForEach` first forces plugin discovery for all enum values, snapshots loaded plugins outside the lock, then invokes callbacks to avoid deadlocks. Name lookup linearly scans `language_names`. Type scavenging searches target images for matching types and lets subclasses adjust included compiler types.

## Dependencies
Uses `PluginManager`, generated `TargetProperties.inc`, `OptionValueProperties`, `Target`, `SymbolFile`, `TypeList`, formatters, and LLVM DWARF language helpers.

## Integration points
Used by type systems, expression language selection, exception breakpoints, formatters, source-file language detection, and target settings.

## Risks
The `language_names` array must remain aligned with enum ordering for direct indexed names. Global plugin caches intentionally leak to avoid destructor-order problems. Base formatter/logical-truth hooks return empty/default results unless language plugins override them.

## Test/build signals
Signals include language string parsing, supported-language printing, exception language mapping, formatter selection, DWARF language round-trips, and generated target-property build checks.
