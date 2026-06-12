# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyOptions.h

## Purpose
`ClangTidyOptions.h` declares clang-tidy global options, per-file options, option providers, configuration parsing, and serialization APIs.

## Important APIs/Data Structures
Key data structures are `FileFilter`, `ClangTidyGlobalOptions`, `ClangTidyOptions`, `ClangTidyValue`, `OptionMap`, `CustomCheckDiag`, `CustomCheckValue`, `ArgList`, `ClangTidyOptionsProvider`, `DefaultOptionsProvider`, `FileOptionsBaseProvider`, `ConfigOptionsProvider`, and `FileOptionsProvider`. Important functions are `getDefaults()`, `mergeWith()`, `merge()`, `getOptions()`, `parseLineFilter()`, `parseConfiguration()`, `parseConfigurationWithDiags()`, and `configurationAsText()`.

## Control Flow
Callers create a provider with global/default/override options. For each file, the provider returns raw option sources and `getOptions()` merges them. File/config providers may discover parent config files or layer command-line `-config` options before final overrides.

## Dependencies
The header depends on Clang diagnostic IDs, LLVM string/path/vfs/memory-buffer support, STL optional/vector/function utilities, and system errors.

## Integration Points
These declarations are consumed by context setup, check option readers, command-line tools, tests, and custom config provider implementations.

## Risks
Many fields are optional; unset and explicitly empty have different meanings for filters and args. `InheritParentConfig` is only meaningful in file/config providers. `ClangTidyValue::Priority` is needed to resolve local-vs-global check option precedence.

## Test/Build Signals
Build signals are successful provider implementations and YAML parser linkage. Runtime signals include correct merged options for multiple files, command-line override precedence, custom config handler support, and expected serialization text.

