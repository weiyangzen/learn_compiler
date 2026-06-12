# Research: sources/llvm-project/lld/test/COFF/Inputs/manifest-lang0.yaml

## Purpose
Resource object containing a manifest resource with language/id variant 0. It helps test how lld merges or selects manifest resources by language.

## Important APIs/Data Structures
Uses AMD64 COFF with one `.rsrc` section, a relocation back to `.rsrc`, and a static `.rsrc` section symbol. The section data encodes a resource tree containing `manifest-lang0`.

## Control Flow
lld reads the resource tree, applies the self-relative relocation, and merges it with other resources or embeds it into the output resource directory.

## Dependencies
Depends on COFF resource section layout, `.rsrc` relocation handling, and lld manifest/resource merge logic.

## Integration Points
Used with `manifest-lang1.yaml` and `manifest-lang2.yaml` in manifest language tests.

## Risks
The resource data is binary-encoded; changing bytes without updating offsets can corrupt the tree. The language variant is the meaningful difference between this and sibling fixtures.

## Test/Build Signals
Expected checks show a manifest resource with the language/id encoded by this fixture and correct merge behavior when multiple variants are linked.

