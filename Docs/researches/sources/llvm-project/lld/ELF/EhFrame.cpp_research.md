# Research: sources/llvm-project/lld/ELF/EhFrame.cpp

## Purpose

`EhFrame.cpp` provides small parsers for `.eh_frame` Common Information Entry data. The linker uses these utilities to discover FDE pointer encodings and whether a CIE/FDE stream uses LSDA data, which affects exception-frame merging and ICF eligibility.

## Important APIs and Data Structures

- `EhReader` is a local cursor over an `InputSectionBase` and byte slice. It reports diagnostics with section-relative locations.
- `EhReader::getFdeEncoding()` scans the CIE augmentation string and returns the `R` augmentation byte, defaulting to `DW_EH_PE_absptr`.
- `EhReader::hasLSDA()` scans the augmentation string and returns whether `L` is present.
- `elf::getFdeEncoding(EhSectionPiece *)` and `elf::hasLSDA(const EhSectionPiece &)` are the exported wrappers declared in `EhFrame.h`.
- Cursor helpers include `readByte`, `skipBytes`, `readString`, `skipLeb128`, `skipAugP`, and `getAugmentation`.

## Control Flow

Callers pass an `EhSectionPiece` representing a CIE. `EhReader::getAugmentation` skips the initial CIE length/id fields, validates CIE version 1 or 3, reads the null-terminated augmentation string, skips code/data alignment factors, and skips the return-address register according to the version. `getFdeEncoding` and `hasLSDA` then walk augmentation characters. Known augmentation records either return data (`R`, `L`) or advance the cursor (`z`, `P`); accepted marker-only characters are `B`, `S`, and `G`. Unknown augmentation characters emit a corrupted `.eh_frame` diagnostic.

## Dependencies

The file depends on `EhFrame.h`, `Config.h`, `InputFiles.h`, `InputSection.h`, `Relocations.h`, `Target.h`, and LLVM DWARF encoding constants. It uses `Ctx` through the owning input section for diagnostics and word-size-dependent pointer encoding decisions.

## Integration Points

The wrappers are used by ELF exception-frame code that splits and combines `.eh_frame` pieces. ICF also depends on LSDA awareness indirectly: `ICF.cpp` asks the synthetic `.eh_frame` section to iterate FDEs with LSDA and marks referenced text sections unique before folding. Target and relocation code depend on the FDE encoding to interpret or rewrite frame references correctly.

## Risks

The parser intentionally understands only the fields needed by the linker. Incorrect skipping of augmentation payloads can desynchronize the cursor and mis-detect FDE encodings or LSDA presence. Unsupported `DW_EH_PE_aligned` and unknown encodings are diagnosed because silently accepting them could produce invalid unwind data. Bounds checks are critical because malformed `.eh_frame` sections come from input object files.

## Test and Build Signals

Build signals include successful compilation with DWARF constants and `EhSectionPiece` declarations. Runtime signals include lld tests for valid CIE versions, malformed/truncated CIE diagnostics, augmentation strings with `z`, `L`, `P`, and `R`, unsupported aligned encodings, `.eh_frame` header generation, exception handling after link, and ICF not folding functions whose FDEs carry distinct LSDA semantics.
