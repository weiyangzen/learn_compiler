# Research: sources/llvm-project/lld/test/COFF/section-size.s

## Purpose
Tests that LLD diagnoses output sections whose combined size exceeds the 4 GiB PE/COFF section limit. The test is specifically aimed at layout arithmetic for very large common allocations.

## Important APIs/Data Structures
`llvm-mc`, `lld-link`, `.lcomm`, `.data`, common symbols, PE section-size limits, and section-size overflow diagnostics.

## Control Flow
The test builds a normal `main` object, two objects with `0x80000000`-byte common allocations, and a third single-object edge case. The active failing link combines the two half-limit objects so `.data` exceeds the maximum representable section size and must be rejected.

## Dependencies
Depends on common-symbol sizing, `.bss`/`.data` placement, section layout arithmetic, and overflow checking before PE header writing. The commented command documents a nearby non-executed scenario without changing lit behavior.

## Integration Points
Covers PE output layout validation before writing an image with impossible section sizes. It is a low-level guard for both user data and compiler-generated common blocks.

## Risks
Missing overflow checks can wrap sizes, produce corrupt headers, or fail later with obscure writer errors. A too-early diagnostic could also reject valid near-limit sections, so the fixture targets a clear over-limit aggregate.

## Test/Build Signals
The expected error is `section larger than 4 GiB: .data`, produced by `not lld-link` on the two-large-object link.
