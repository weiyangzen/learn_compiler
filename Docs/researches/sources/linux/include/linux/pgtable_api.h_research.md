# Research: sources/linux/include/linux/pgtable_api.h

## Purpose
`pgtable_api.h` is a minimal wrapper that exposes the generic page-table API by including `linux/pgtable.h`.

## Important APIs/Data Structures
The file declares no symbols of its own. All effective APIs and data structures come from `linux/pgtable.h`, including page-table traversal, PTE mutation, lazy MMU, and transparent huge page helpers.

## Control Flow
There is no runtime control flow. Preprocessor inclusion redirects consumers to the full page-table helper contract.

## Dependencies
The only dependency is `linux/pgtable.h`, which in turn depends on architecture page-table definitions from `<asm/pgtable.h>`.

## Integration Points
This file is an include-path compatibility surface for code that wants a named page-table API header without depending directly on `pgtable.h`.

## Risks
The risk is semantic ambiguity: because it is only an include wrapper, any behavior, configuration guard, or architecture override comes from `pgtable.h`. Consumers should not expect this file to provide a smaller or independent API boundary.

## Test/Build Signals
Compilation of any translation unit including `linux/pgtable_api.h` is the primary signal. Include-what-you-use or header dependency checks should confirm it expands successfully to `linux/pgtable.h`.
