# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/HeaderIncludeCycleCheck.cpp

## Purpose
Implements a preprocessor-driven check for direct and indirect cyclic dependencies among user headers.

## Important APIs/Data Structures
`Include` stores a `FileEntry`, display name, and include location. `CyclicDependencyCallbacks` derives from `PPCallbacks` and keeps an include stack, pending include location, and compiled ignore regexes.

## Control Flow
`FileChanged` pushes and pops user files as the preprocessor enters and exits them. `InclusionDirective` records the next include location and checks whether the included file is already on the stack. Direct self-inclusion emits a specific diagnostic; indirect cycles emit a cycle diagnostic plus notes for valid include-path entries. `EndOfMainFile` asserts stack cleanup in debug builds.

## Dependencies
Uses Clang `PPCallbacks`, `Preprocessor`, `SourceManager`, file entries, LLVM path helpers, regexes, and option list parsing.

## Integration Points
`HeaderIncludeCycleCheck::registerPPCallbacks` installs the callback; `storeOptions` persists `IgnoredFilesList`. Registered as `misc-header-include-cycle`.

## Risks
The check observes only user files and uses real paths plus regex ignores. Missing file entries, invalid locations, symlinks, or generated include behavior can reduce note quality or suppress diagnostics.

## Test/Build Signals
Tests should cover direct self-include, multi-file cycles, ignored file regexes, system-header exclusion, and note chains. Build must confirm PP callback signature compatibility.
