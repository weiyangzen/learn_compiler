# Research: sources/llvm-project/lld/test/COFF/Inputs/manifest-lang2.yaml

## Purpose
Resource object containing a third manifest language/resource variant. It extends manifest merge tests beyond a binary pair.

## Important APIs/Data Structures
Uses the same `.rsrc` COFF structure as the sibling manifest fixtures, with section data encoding `manifest-lang2` and a relocation to `.rsrc`.

## Control Flow
lld applies the resource relocation and processes this resource tree alongside other manifest inputs, preserving the encoded language variant as required.

## Dependencies
Depends on resource directory layout and lld's manifest/resource combining code.

## Integration Points
Used with manifest-lang0 and manifest-lang1 in tests that validate deterministic handling of multiple manifest languages.

## Risks
Binary offsets and language fields must stay aligned. Copying data from another variant would remove the coverage distinction.

## Test/Build Signals
Expected output/resource inspection shows the third manifest variant represented exactly where the test expects it.

