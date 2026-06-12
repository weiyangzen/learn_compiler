# Research: sources/libunwind/src/mi/_ReadULEB.c

## Purpose
- This file exists to decode unsigned LEB128 integers from a byte stream and advance the caller pointer.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `_ReadULEB`.
- Important data structures/types mentioned here: `unw_word_t`.
- Direct includes: `<libunwind.h>`.

## Control Flow
- `_ReadULEB` is mostly self-contained and uses if x1, while x1.

## Dependencies
- Compile-time dependencies come from `<libunwind.h>`.

## Integration Points
- Integration is mostly structural: the file supplies helper declarations or constants that other backend translation units depend on.

## Risks
- The code is thin and mostly delegates elsewhere, so its main risk is behavioral drift when paired helpers or accessors change without corresponding updates here.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.

