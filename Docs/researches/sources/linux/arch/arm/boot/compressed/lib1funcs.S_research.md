# Research: sources/linux/arch/arm/boot/compressed/lib1funcs.S

## Purpose
Imports the ARM low-level helper routines needed by the decompressor, notably the EABI unsigned divide/modulo support routines.

## Important APIs/Data Structures
The local file names `__aeabi_uidivmod` as the motivating symbol, but the actual exported helpers come from the included `../../lib/lib1funcs.S` implementation.

## Control Flow
This wrapper has no independent control flow. The assembler substitutes the common ARM arithmetic helper implementation into the compressed boot image so C code can link against it.

## Dependencies
Directly depends on `../../lib/lib1funcs.S`. Indirect dependencies are the EABI helper contracts expected by compiler-generated code in `misc.c`, `string.c`, and any decompressor-side library routines.

## Integration Points
The file bridges the stripped-down decompressor environment with generic ARM runtime support normally supplied elsewhere in the kernel or toolchain runtime. Without it, compiler-emitted division helpers would fail to resolve.

## Risks
The main risk is silent dependency expansion: if compiler code generation starts requiring helpers beyond those included here, the compressed boot link can fail unexpectedly. The wrapper also inherits any architectural assumptions from the shared implementation.

## Test/Build Signals
A successful decompressor link confirms the needed lib1 helper symbols are present. Runtime validation is indirect: code paths that perform integer division during decompression must execute without landing in `__div0` or unresolved helper traps.
