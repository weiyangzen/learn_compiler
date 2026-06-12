# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/blocks.s

## Purpose
This assembly test verifies NativePDB block-range reconstruction from CodeView lexical block records.

## Important APIs/data structures
The file emits a `main` function and `.debug$S` records including `S_GPROC32_ID`, `S_FRAMEPROC`, `S_LOCAL`, `S_BLOCK32`, `S_END`, and build/type records.

## Control flow
`llvm-mc` assembles the object, `lld-link` links it with full debug info and a fixed image base, and LLDB runs `image lookup -a 0x140001014 -v`.

## Dependencies
It requires `lld`, `x86`, `llvm-mc`, `lld-link`, `%lldb`, and `FileCheck`.

## Integration points
It targets NativePDB CodeView procedure parsing, lexical block hierarchy construction, address range mapping, and verbose image lookup.

## Risks
Block start/end offsets are easy to misinterpret relative to procedure ranges; failures may show locals in the wrong scope or omit nested block ranges.

## Test/build signals
Expected output shows `Function ... name = "main"` with range `[0x140001000-0x140001044)` and nested `Blocks` including `[0x140001014-0x14000103b)`.
