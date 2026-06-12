# Research: sources/llvm-project/lld/test/COFF/Inputs/icf-safe.s

## Purpose
Provides two identical read-only COMDAT data sections named `non_addrsig1` and `non_addrsig2` for Identical Code Folding safety tests involving address-significance metadata.

## Important APIs/Data Structures
Uses `.section .rdata,"dr",one_only,<symbol>`, global labels `non_addrsig1`/`non_addrsig2`, and identical `.byte 3` contents.

## Control Flow
The assembler emits two one-only COMDATs with identical payloads. lld's ICF logic decides whether these can be folded based on section kind, COMDAT rules, and address-significance context supplied by the surrounding test.

## Dependencies
Depends on COFF COMDAT selection semantics, `.rdata` section flags, and lld's ICF/addrsig implementation.

## Integration Points
Used in COFF ICF tests to ensure safe folding decisions for data symbols that may or may not be address significant.

## Risks
Any content difference would defeat the identical-data scenario; changing COMDAT selection from `one_only` changes the deduplication contract.

## Test/Build Signals
Validation should inspect symbol RVAs or map/readobj output to confirm whether the two sections are folded according to the test's ICF mode.

