# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/IncludeSpeller.cpp

## Purpose
Implements include spelling strategy dispatch and the default spelling behavior.

## Important APIs/data structures
Instantiates `IncludeSpellingStrategy`, defines internal `DefaultIncludeSpeller`, and implements `spellHeader`.

## Control flow
On first use, `spellHeader` builds a static vector of registered custom spellers followed by the default speller. It invokes each until a nonempty spelling is returned. The default handles standard, verbatim, and physical headers using `HeaderSearch::suggestPathToFileForDiagnostics`.

## Dependencies
Depends on `IncludeSpeller.h`, `Types.h`, LLVM `Registry`, `SmallVector`, and clang header-search/file-manager behavior.

## Integration points
Used by `analyze`, `fixIncludes` decisions, and HTML report insertion suggestions.

## Risks
The static registry snapshot is process-lifetime state. Physical header spelling depends on VFS current working directory, main-file real path, and header search heuristics.

## Test/build signals
CLI tests that expect `+ "foo.h"` or generated final code indirectly validate spelling.
