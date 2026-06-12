# Research: sources/llvm-project/lld/MachO/EhFrame.cpp

## Purpose
Implements EH-frame byte readers and conversion from implicit PC-relative EH-frame fields to explicit Mach-O relocation pairs.

## Important APIs and Data Structures
Implements all `EhReader` methods and `EhRelocator` methods. The local template `createSubtraction<Invert>()` constructs paired subtractor and unsigned relocations to encode either `target - PC` or `PC - target`.

## Control Flow
Reader methods check bounds before consuming bytes, words, pointers, null-terminated strings, or LEB128 data. `readLength()` handles 32-bit length fields and DWARF64 extended lengths, then validates that the entry fits within the data. Relocation creation builds a subtractor relocation against one referent and an unsigned relocation against the other, adjusting the addend by `off` with sign depending on inversion. `commit()` appends new relocations after parsing to avoid invalidating existing iterators.

## Dependencies
Uses `EhFrame.h`, `InputFiles.h`, LLD error handling, DWARF constants, endian helpers, `target->subtractorRelocType`, and `target->unsignedRelocType`.

## Integration Points
Input file parsing calls these helpers while interpreting `__eh_frame`. Later relocation and writer phases handle the explicit relocations like ordinary Mach-O relocations. Error messages include object-file identity and `__eh_frame` offsets.

## Risks
`skipValidLength()` assumes the length has already been validated. DWARF64 is marked with a FIXME for testing. `createSubtraction()` asserts the subtrahend is a symbol in one path; unexpected section referents can break debug builds. Target relocation kinds must be valid for the architecture.

## Test and Build Signals
Useful signals are malformed EH-frame fatal diagnostics, successful conversion of FDE CIE/function/LSDA PC-relative fields, relocatable output containing explicit subtractor pairs, and target-specific tests for both 4-byte and 8-byte pointer encodings.
