# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/discontinuous-inline-function.s

## Purpose
This test verifies LLDB presentation of an inlined function whose ranges are discontinuous inside a discontinuous caller. The lookup target is `look_me_up`, but expected output includes inline context for `foo_inl`.

## Important APIs/Data Structures
The file defines text fragments, `.debug_info`, `.debug_abbrev`, and `.debug_rnglists`. The DIE tree includes an abstract/inlined subroutine relationship and range lists for both outer `foo` blocks and inner `foo_inl` ranges.

## Control Flow
`llvm-mc` assembles the object. LLDB runs `image lookup -v -n look_me_up`; lookup must resolve the address to a call stack-like inline summary and print block ranges for both the function and inlined subroutine.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and DWARF range-list/inline-subroutine handling.

## Integration Points
This integrates inlined-function lookup, block range formatting, and discontinuous range handling.

## Risks
Risks include dropping inline context when the caller has multiple ranges, misformatting negative offsets in the summary, or reporting only one range for `foo_inl`.

## Test and Build Signals
Passing output shows `foo - 3 [inlined] foo_inl + 1`, outer ranges `[0x0-0x4)[0x5-0x8)`, and inner ranges `[0x1-0x3)[0x6-0x7)`.
