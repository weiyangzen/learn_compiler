# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyOptions.cpp

## Purpose
`ClangTidyOptions.cpp` implements YAML parsing/serialization, option defaults, option merging, and file/config providers for clang-tidy configuration.

## Important APIs/Data Structures
Important APIs and data mappings include YAML traits for `FileFilter`, `LineRange`, `OptionMap`, custom checks, glob-list variants, `ClangTidyOptions::getDefaults()`, `mergeWith()`, `merge()`, `ClangTidyOptionsProvider::getOptions()`, `DefaultOptionsProvider`, `ConfigOptionsProvider`, `FileOptionsProvider`, `FileOptionsBaseProvider`, `parseLineFilter()`, `parseConfiguration()`, `parseConfigurationWithDiags()`, and `configurationAsText()`.

## Control Flow
Configuration is read as YAML into optional fields. Providers produce ordered raw option sources from binary defaults, parent `.clang-tidy` files, `-config`, and command-line overrides. `getOptions()` merges sources with increasing priority. File providers normalize paths, walk parent directories, cache discovered config files, support inheritance, and reverse parent config order so closer files win.

## Dependencies
The file depends on LLVM YAML traits, VFS, memory buffers, path utilities, debug logging, string helpers, `ClangTidyModuleRegistry` for module default options, and Clang diagnostic level enums.

## Integration Points
It integrates command-line parsing and filesystem-based `.clang-tidy` discovery with the runtime `ClangTidyContext`. Module default options are merged into defaults, and serialized text feeds config dumping or tests.

## Risks
Config parsing accepts `Checks` and `WarningsAsErrors` as either strings or sequences. Empty config files are skipped. Cache keys are directory strings from normalized paths. `InheritParentConfig` affects search termination and can make option precedence subtle. `CheckOptions` priorities are adjusted during merge and later used by local/global option lookup.

## Test/Build Signals
Test/build signals include YAML round trips, diagnostics from `parseConfigurationWithDiags()`, line-filter parsing, inherited and non-inherited `.clang-tidy` behavior, override precedence, empty-file skip behavior, and stable sorted `CheckOptions` output.

