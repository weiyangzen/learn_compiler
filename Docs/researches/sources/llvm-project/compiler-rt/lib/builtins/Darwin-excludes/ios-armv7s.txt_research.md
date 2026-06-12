# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/ios-armv7s.txt

## Purpose
This manifest excludes builtin routines from the Darwin iOS armv7s builtins library for symbols supplied by the platform or excluded for that architecture/deployment combination.

## Important APIs/Data Structures
It is a newline-delimited symbol list very close to the armv7 list, covering ARM EABI routines, 128-bit integer helpers, TF/quad floating-point helpers, and `trampoline_setup`. One notable entry is `multf`, which differs from the `multf3` spelling used in the armv7 manifest.

## Control Flow
There is no runtime flow. Build logic consumes the list to filter builtins for the `ios-armv7s` Darwin slice.

## Dependencies
It depends on Darwin builtins filtering and compiler-rt's naming convention between builtin source files and exported runtime symbols.

## Integration Points
The manifest is tracked by the `Darwin-excludes` CMake subdirectory and contributes to Apple-specific builtins archive generation.

## Risks
The `multf` spelling should be treated carefully because a typo would silently fail to exclude `multf3`. Any mismatch with platform-provided symbols can cause duplicate symbols or missing builtin implementations.

## Test/Build Signals
Inspecting the iOS armv7s builtins archive should show the listed symbols absent, and Darwin builtins tests should link for the target deployment.
