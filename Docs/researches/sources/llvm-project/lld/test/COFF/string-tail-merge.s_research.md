# Research: sources/llvm-project/lld/test/COFF/string-tail-merge.s

## Purpose
Tests COFF string tail merging and the opt-out controls that preserve unmerged string layout.

## Important APIs/Data Structures
`llvm-mc`, `lld-link`, `/opt:lldtailmerge`, `/opt:nolldtailmerge`, `/opt:noicf`, `llvm-objdump -s`, `.rdata`, and address constants in `.text`.

## Control Flow
The object is linked under default, explicitly enabled, ICF-disabled-plus-enabled, ICF-disabled, and explicitly disabled modes. Object dumps compare `.text` pointers and `.rdata` contents for merged vs unmerged string tails.

## Dependencies
Depends on string-literal section merging, tail-merge optimization, ICF option interactions, and PE image layout.

## Integration Points
Covers size-optimization behavior visible in both readonly data layout and references emitted into code/data.

## Risks
Incorrect tail merging can point references into the wrong string encoding or apply despite user opt-out.

## Test/Build Signals
FileCheck compares exact `.text` address bytes and `.rdata` bytes for merged `CHECK` and unmerged `NOSTM` modes.
