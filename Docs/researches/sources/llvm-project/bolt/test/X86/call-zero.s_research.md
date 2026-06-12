# Research: sources/llvm-project/bolt/test/X86/call-zero.s

## Purpose
This test verifies that BOLT recognizes and ignores a direct function call to address zero rather than treating it as a normal resolvable call target.

## Important APIs/Data Structures
The only function is `main`, with `FDATA` describing a conditional branch and a call-site edge. The specific instruction under test is `callq 0` in block `.LFT0`.

## Control Flow
`main` sets `%eax` to zero, tests it, conditionally skips `.LFT0`, and otherwise executes `callq 0` before falling to the return block.

## Dependencies
The test depends on `llvm-mc`, `%clang`, `llvm-bolt`, and `FileCheck`.

## Integration Points
It exercises BOLT disassembly, CFG construction, call-target classification, and diagnostic logging at verbosity level 2.

## Risks
Treating address zero as a valid internal target could create bogus symbols, invalid CFG edges, or relocation/update work for a null call.

## Test/Build Signals
BOLT must emit the diagnostic `Function main has a call to address zero.` and continue successfully.

