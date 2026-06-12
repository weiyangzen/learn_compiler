# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/ios-armv7.txt

## Purpose
This manifest excludes builtin routines from the Darwin iOS armv7 builtins library when those symbols are expected to be provided by the platform or are not suitable for that deployment slice.

## Important APIs/Data Structures
The file is a newline-delimited symbol list. It includes ARM EABI routines (`aeabi_*`), 128-bit integer helpers (`*ti*`), quad/TF floating-point helpers (`addtf3`, `divtf3`, `multf3`, `powitf2`, `subtf3`), and `trampoline_setup`.

## Control Flow
There is no runtime control flow. Darwin builtins CMake logic reads the list and filters matching builtin source/symbol entries for the `ios-armv7` slice.

## Dependencies
It depends on the Darwin builtins build machinery and the source-to-symbol naming convention used by compiler-rt builtins.

## Integration Points
The parent builtins CMake file adds `Darwin-excludes` on Apple, and the subdirectory CMake file tracks this manifest as a configure dependency.

## Risks
Removing a symbol can duplicate platform-provided routines or break ABI assumptions. Adding a symbol can omit a routine needed by older iOS armv7 targets. The list must stay synchronized with Darwin platform availability.

## Test/Build Signals
Apple builtins configuration should re-run when this file changes, and the resulting iOS armv7 builtins archive should not contain the listed symbols.
