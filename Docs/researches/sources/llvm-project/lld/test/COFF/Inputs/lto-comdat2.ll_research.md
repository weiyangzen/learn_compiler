# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-comdat2.ll

## Purpose
Second LLVM IR module in the LTO COMDAT pair. It mirrors `lto-comdat1.ll` but exposes caller `f2`.

## Important APIs/Data Structures
Defines `$comdat = comdat any`, `@f2`, and a `linkonce_odr` `@comdat` body in the same COMDAT group.

## Control Flow
When linked with `lto-comdat1.ll`, duplicate `@comdat` definitions are coalesced while `f2` remains as a distinct user-visible function.

## Dependencies
Depends on LLVM LTO and COFF COMDAT lowering.

## Integration Points
Complements `lto-comdat1.ll` for testing duplicate LTO COMDAT resolution across modules.

## Risks
If this file diverges from the first module's COMDAT signature, it may test ODR mismatch or duplicate symbol behavior instead of intended coalescing.

## Test/Build Signals
Expected checks show successful LTO link and only one selected COMDAT implementation serving both callers.

