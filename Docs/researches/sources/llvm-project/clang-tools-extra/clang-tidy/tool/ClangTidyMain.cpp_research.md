# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/ClangTidyMain.cpp

## Purpose
Implements the command-line driver logic for the `clang-tidy` executable: option parsing, configuration loading, validation modes, running checks, applying fixes, exporting replacements, and determining exit status.

## Important APIs/Data Structures
Defines many `llvm::cl` options, including `--checks`, `--warnings-as-errors`, header filters, line filters, fix modes, config/config-file, profile output, module-header parsing, VFS overlay, custom checks, removed args, and verification controls. Important helpers include `createOptionsProvider`, `getVfsFromFile`, `createBaseFS`, `verifyChecks`, `verifyOptions`, `verifyFileExtensions`, `printStats`, and `clangTidyMain`.

## Control Flow
`clangTidyMain()` initializes LLVM, expands response files, parses common options, creates an overlay filesystem, builds an options provider from defaults, command-line overrides, config text, config file, or `.clang-tidy` discovery, and computes enabled checks. It handles `--explain-config`, `--list-checks`, `--dump-config`, and `--verify-config` as early exits. For normal execution it validates input files/checks, initializes target info, runs `runClangTidy`, applies or suppresses fixes based on `--fix`, `--fix-errors`, and `--fix-notes`, optionally exports YAML fixes, prints stats, and returns nonzero for errors or warnings-as-errors.

## Dependencies
Depends on core clang-tidy APIs (`ClangTidy.h`, `GlobList.h`, `ClangTidyForceLinker.h`), Clang Tooling `CommonOptionsParser`, LLVM command-line, VFS, plugin loader, process, target selection, and diagnostics coloring utilities.

## Integration Points
This file is the bridge between shell invocation and the clang-tidy library. It consumes compilation databases through `CommonOptionsParser`, config providers through clang-tidy, and error/fix handling through `handleErrors` and `exportReplacements`.

## Risks
Option precedence is subtle: defaults, config files, command-line overrides, and line filters must merge correctly. `--config` and `--config-file` must remain mutually exclusive. Exit-code behavior around `--fix-errors` is intentionally special. VFS overlay failures, response-file expansion, and config verification all have user-facing diagnostics.

## Test/Build Signals
Build signal comes from `clangTidyMain` target. Behavioral tests should cover command-line modes, invalid config suggestions, line filters, empty checks, fix/export behavior, response files, VFS overlays, and warning/error exit codes.
