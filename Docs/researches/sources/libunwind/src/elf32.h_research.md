# Research: sources/libunwind/src/elf32.h

## Purpose
Defines the preprocessor specialization boundary for the 32-bit ELF helper instantiation.

## Important APIs/Data Structures
Its only substantive action is setting `UNW_ELF_CLASS` to `UNW_ELFCLASS32` if not already defined, then including `elfxx.h`.

## Control Flow
No runtime behavior. It shapes how `elfxx.c` and `elfxx.h` expand their width-dependent macros and declarations.

## Dependencies
Depends entirely on `elfxx.h` and the macro protocol shared with `elf64.h`.

## Integration Points
Included by `elf32.c` and any other site that needs the 32-bit generic ELF declarations specialized before compilation.

## Risks
Incorrect include ordering or prior macro definitions can select the wrong ELF width and generate inconsistent symbols.

## Test/Build Signals
Compile-time correctness is the main concern. The presence of `_Uelf32_*` symbols in the build is the practical signal.
