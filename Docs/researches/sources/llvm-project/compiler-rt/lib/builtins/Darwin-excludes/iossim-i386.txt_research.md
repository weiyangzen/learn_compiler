# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/iossim-i386.txt

## Purpose
This manifest excludes builtins for the i386 iOS simulator slice.

## Important APIs/Data Structures
The file is a newline-delimited list of 41 unique symbols repeated twice, covering 128-bit integer helpers, x87/TF conversion helpers, TF arithmetic helpers, and `trampoline_setup`.

## Control Flow
There is no runtime flow. Darwin builtins filtering consumes the list to remove symbols from the i386 simulator builtins archive.

## Dependencies
It depends on Apple builtins CMake filtering and source/symbol mapping for i386 and simulator targets.

## Integration Points
It combines with the generic `iossim.txt` exclusion and is tracked by the subdirectory CMake file for reconfiguration.

## Risks
The duplicate half of the file may be harmless if filtering de-duplicates internally, but it is a maintenance risk. Removing duplicates should be verified against the Darwin filtering implementation.

## Test/Build Signals
The i386 simulator archive should omit the listed symbols. A configure dependency should be triggered when the file changes.
