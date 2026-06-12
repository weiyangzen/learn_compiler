# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_ranges.s

## Purpose
This test validates legacy `.debug_ranges` decoding for lexical block ranges inside a function. It checks that LLDB prints discontinuous block ranges for a symbol lookup.

## Important APIs/Data Structures
The file contains `.debug_abbrev`, `.debug_info`, and `.debug_ranges`. Function `ranges` has an enclosing range `[0x0-0x4)`, and a child lexical block references range-list entries for `[0x1-0x2)` and `[0x3-0x4)`.

## Control Flow
`llvm-mc` assembles the object. LLDB runs `image lookup -v -s lookup_ranges`, resolves that symbol back to function `ranges`, and dumps nested block information with the decoded range list.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and legacy DWARF range-list semantics.

## Integration Points
This integrates function lookup, DIE tree traversal, and range-list expansion for lexical blocks.

## Risks
Risks include treating discontinuous ranges as one contiguous block, losing the child block, or applying the wrong base address to range entries.

## Test and Build Signals
The expected signal is a child block line with `ranges = [0x00000001-0x00000002)[0x00000003-0x00000004)`.
