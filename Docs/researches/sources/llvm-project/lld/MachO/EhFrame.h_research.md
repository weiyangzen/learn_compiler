# Research: sources/llvm-project/lld/MachO/EhFrame.h

## Purpose
Declares helper classes for parsing and relocating Mach-O `__eh_frame` entries. Most parsing is coupled with input-file loading elsewhere; this header provides safe readers and relocation synthesis primitives.

## Important APIs and Data Structures
`EhReader` wraps an object file, byte data, and section offset, and exposes `readLength()`, `skipValidLength()`, `readByte()`, `readU32()`, `readPointer()`, `readString()`, `skipLeb128()`, and `failOn()`. `EhRelocator` stores an input section and pending `Relocation`s, with `makePcRel()`, `makeNegativePcRel()`, and `commit()`.

## Control Flow
`EhReader` consumers parse CIE/FDE records by advancing an offset with bounds checks and fatal diagnostics that include `__eh_frame` offsets. `EhRelocator` turns implicit PC-relative encodings in EH-frame data into explicit subtractor and unsigned relocation pairs, then appends them to the input section when parsing completes.

## Dependencies
Includes `InputSection.h`, `Relocations.h`, LLD LLVM aliases, LLVM `ArrayRef`, `PointerUnion`, and `SmallVector`. The implementation depends on target relocation kinds for subtractor and unsigned relocations.

## Integration Points
Input-file parsing uses these helpers when ingesting EH frames. ICF later treats unwind/EH-frame sections specially through symbol unwind entries. Writer relocation application consumes the explicit relocations produced here.

## Risks
The header documents DWARF64 support but the implementation notes limited testing. Relocation synthesis assumes subtractor relocation support on the target; ARM64_32 currently marks those types invalid. `makePcRel()` assumes the section has a usable first symbol for PC anchoring.

## Test and Build Signals
Signals include EH-frame parsing tests for CIE/FDE length validation, malformed strings/LEB128s, 32-bit and 64-bit pointer sizes, generated subtractor relocations, and integration with compact unwind/ICF.
