# Research: sources/libunwind/src/elf64.h

## Purpose
Selects the 64-bit ELF specialization for the shared ELF helper declarations and implementation.

## Important APIs/Data Structures
Sets `UNW_ELF_CLASS` to `UNW_ELFCLASS64` unless already defined, then includes `elfxx.h`.

## Control Flow
No runtime logic is present. Its role is entirely preprocessor-driven.

## Dependencies
Depends on `elfxx.h` and the macro conventions shared with `elf32.h`.

## Integration Points
Consumed by `elf64.c` and any build path that needs 64-bit ELF helper declarations before including the generic implementation.

## Risks
As with `elf32.h`, wrong macro state at include time can generate incorrect symbol names or mixed-width assumptions.

## Test/Build Signals
Compile-time success and expected `_Uelf64_*` symbol generation are the relevant indicators.
