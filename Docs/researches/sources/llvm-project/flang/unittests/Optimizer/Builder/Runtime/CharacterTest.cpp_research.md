# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/CharacterTest.cpp

## Purpose
This GoogleTest file validates runtime-call generation for character intrinsics and helper operations, including trimming, adjusting, comparison, indexing, scanning, verification, and repetition.

## Important APIs/Data Structures
- Runtime generators include `genAdjustL`, `genAdjustR`, `genCharCompare`, `genIndex`, `genIndexDescriptor`, `genRepeat`, `genTrim`, `genScanDescriptor`, `genScan`, `genVerifyDescriptor`, and `genVerify`.
- `RuntimeCallTest` supplies common types such as character, integer, and box types.
- Character builder helpers create character boxes where needed.
- `checkCallOp`, `checkCallOpFromResultBox`, and direct operation inspection verify call names and argument counts.

## Control Flow
Each `TEST_F` builds placeholder FIR values for strings, sets, back flags, result boxes, or lengths, invokes one runtime generator, and asserts the emitted runtime symbol such as `_FortranAAdjustl`, `_FortranAAdjustr`, `_FortranACharacterCompare`, `_FortranAIndex`, `_FortranARepeat`, `_FortranATrim`, `_FortranAScan`, or `_FortranAVerify`.

## Dependencies
The file includes character runtime builder headers, the shared runtime-call fixture, GoogleTest, and `flang/Optimizer/Builder/Character.h`.

## Integration Points
These generators are used by lowering for Fortran character intrinsics and comparisons. They bridge FIR/HLFIR character value representation to the Flang runtime ABI.

## Risks
The test checks generated call shape rather than string semantics. Character kind, length, descriptor-vs-raw-buffer variants, and location-argument policy are all sensitive integration details.

## Test/Build Signals
Included in `FlangOptimizerTests`. Passing indicates the covered character runtime builders emit the expected runtime entry points and argument counts.
