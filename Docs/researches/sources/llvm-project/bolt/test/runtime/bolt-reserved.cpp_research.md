# Research: sources/llvm-project/bolt/test/runtime/bolt-reserved.cpp

## Purpose
This runtime test verifies BOLT uses reserved binary space for new sections when available and diagnoses when the reserved area is too small.

## Important APIs/data structures
Inline assembly defines `__bolt_reserved_start` and `__bolt_reserved_end` around a `.space` region in `.text`. The `TINY` macro controls whether the reserved size is `8192 * 1024` bytes or one byte.

## Control flow
`main` simply returns zero; all meaningful behavior is in the linker-visible reserved symbols and BOLT's output allocation.

## Dependencies
The test uses `%clangxx`, linker option `-Wl,-q`, BOLT, `FileCheck`, and a no-EH-frame-header tiny build variant.

## Integration points
It targets BOLT section allocation and reserved-space discovery through special symbols.

## Risks
Failure to honor reserved space may grow binaries unexpectedly or conflict with loaders. Conversely, accepting an undersized reservation can corrupt output layout.

## Test/build signals
Normal BOLT output must include `using reserved space`, while the tiny variant must fail with a reserved-space-too-small error.
