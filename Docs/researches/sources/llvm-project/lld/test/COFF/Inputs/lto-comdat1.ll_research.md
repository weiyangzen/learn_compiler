# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-comdat1.ll

## Purpose
First of two LLVM IR modules defining the same `linkonce_odr` COMDAT function. It tests LTO COMDAT merging and duplicate elimination.

## Important APIs/Data Structures
Defines `$comdat = comdat any`, external function `@f1`, and `define linkonce_odr void @comdat() comdat`.

## Control Flow
`f1` calls `comdat`; when linked with the second module, LTO and lld must keep one compatible COMDAT definition and redirect both references correctly.

## Dependencies
Depends on LLVM IR COMDAT semantics, LTO symbol resolution, and COFF COMDAT emission.

## Integration Points
Paired with `lto-comdat2.ll` in COFF LTO tests.

## Risks
Changing linkage from `linkonce_odr` or selection kind `any` changes deduplication semantics and may stop testing COMDAT coalescing.

## Test/Build Signals
Expected signals are link success, one retained `comdat` implementation, and both `f1`/`f2` references resolved when paired.

