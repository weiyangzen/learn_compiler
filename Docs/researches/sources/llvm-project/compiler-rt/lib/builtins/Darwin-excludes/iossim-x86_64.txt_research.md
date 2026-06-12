# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/iossim-x86_64.txt

## Purpose
This manifest excludes selected builtins from the x86_64 iOS simulator slice.

## Important APIs/Data Structures
The file contains six unique symbols repeated twice: `addtf3`, `divtf3`, `multf3`, `powitf2`, `subtf3`, and `trampoline_setup`.

## Control Flow
There is no execution flow. The Darwin build reads the list as a symbol filter for x86_64 simulator builtins.

## Dependencies
It depends on Darwin builtins filtering and platform-provided support for the excluded TF arithmetic and trampoline routines.

## Integration Points
It works alongside `iossim.txt` and the parent builtins CMake Apple path.

## Risks
The duplicated entries are likely redundant but should not be cleaned up without verifying filter behavior. Missing an exclusion can create duplicate symbols in simulator links.

## Test/Build Signals
Symbol inspection of the x86_64 iOS simulator builtins archive should show these routines absent.
