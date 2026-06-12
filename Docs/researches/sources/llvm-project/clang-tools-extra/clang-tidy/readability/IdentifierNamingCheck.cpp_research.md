# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/IdentifierNamingCheck.cpp

## Purpose
Implements the large readability check that enforces naming styles for many identifier categories, including variables, functions, methods, fields, macros, types, template parameters, Objective-C ivars, concepts, and optional Hungarian notation.

## Important APIs/Data Structures
The file defines `StyleKind` values through the `NAMING_KEYS` macro, style-name tables, primitive/user-defined Hungarian type tables, option enum mappings, `NamingStyle`, `FileStyle`, and `HungarianNotation` behavior. It uses cached per-directory `FileStyle` entries and real-path caches to support `GetConfigPerFile`.

## Control Flow
Construction builds the main file style and caches it. `getFileStyleFromOptions` reads per-kind `Case`, `Prefix`, `Suffix`, `IgnoredRegexp`, and `HungarianPrefix` options plus Hungarian notation suboptions. `getDeclFailureInfo` and `getMacroFailureInfo` select the active file style, classify the declaration or macro into a `StyleKind`, check ignored regexes and style matching, generate a fixed spelling, and return `RenamerClangTidyCheck::FailureInfo` for the base renamer to diagnose and fix.

## Dependencies
Depends on `RenamerClangTidyCheck`, clang AST utilities, inheritance metadata, preprocessor tokens, path utilities, regex, YAML boolean parsing, `GlobList`, and clang-tidy per-file option lookup.

## Integration Points
This implementation plugs into the generic renamer check framework, so declaration and macro rename diagnostics are handled by inherited infrastructure. It also integrates with clang-tidy’s configuration lookup per file, allowing included files to use different naming policies when enabled.

## Risks
Identifier splitting and type-text extraction are heuristic and can fail for complex declarations, macros, templates, dependent code, or unusual formatting. Per-file configuration caching depends on stable real paths and check enablement. Hungarian notation generation is sensitive to source text and type spelling rather than only canonical AST type information.

## Test/Build Signals
Tests should cover every major `StyleKind`, case conversion modes, prefix/suffix handling, ignored regex, macro definitions, per-file config, anonymous fields, main-like parameters, Hungarian prefixes, failed word splitting, and rename fix-it correctness.
