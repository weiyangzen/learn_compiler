# Research: sources/llvm-project/lld/test/COFF/Inputs/manifest-lang1.yaml

## Purpose
Resource object containing a manifest resource variant named/encoded as `manifest-lang1`. It supports manifest language merge coverage.

## Important APIs/Data Structures
Defines an AMD64 `.rsrc` section with initialized data, a relocation at virtual address 72 to `.rsrc`, and a static `.rsrc` symbol.

## Control Flow
The linker consumes the resource directory data, fixes the RVA relocation, and combines or compares this language variant with other manifest resource inputs.

## Dependencies
Depends on COFF resource parsing and lld resource merge semantics.

## Integration Points
Companion to manifest-lang0 and manifest-lang2 for multi-language manifest tests.

## Risks
The only semantic distinction is embedded resource bytes; accidental normalization can make the variants indistinguishable.

## Test/Build Signals
Tests should observe the language-1 manifest resource retained, merged, or diagnosed according to the parent test's expectations.

