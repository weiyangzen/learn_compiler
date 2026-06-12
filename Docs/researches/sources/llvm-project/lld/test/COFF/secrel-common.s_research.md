# Research: sources/llvm-project/lld/test/COFF/secrel-common.s

## Purpose
Checks section-relative relocation resolution against common symbols that are allocated into `.bss` merged with `.data`.

## Important APIs/Data Structures
`llvm-mc`, `lld-link`, `llvm-readobj --sections --section-data`, common symbols, `.secrel32`, and section-index relocations.

## Control Flow
The object is linked and output sections are dumped. FileCheck verifies `.rdata` contains the expected section-relative and section-index values and `.data` has the expected allocated size.

## Dependencies
Depends on common-symbol allocation, `.bss` to `.data` output merging, and COFF relocation application.

## Integration Points
Covers how data/debug records that refer to common symbols observe their final output section placement.

## Risks
Wrong common-symbol placement or section index can break runtime metadata and debug records.

## Test/Build Signals
The `.rdata` bytes must match `00020000 03000000`, and `.data` must have `VirtualSize: 0x204`.
