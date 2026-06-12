# Research: sources/llvm-project/lld/ELF/EhFrame.h

## Purpose

`EhFrame.h` declares the minimal `.eh_frame` parsing helpers exposed to the rest of the ELF linker. It keeps the implementation details of CIE augmentation parsing in `EhFrame.cpp` while allowing other passes to query FDE encoding and LSDA presence.

## Important APIs and Data Structures

- `struct EhSectionPiece` is forward declared as the piece-level representation of `.eh_frame` content.
- `uint8_t getFdeEncoding(EhSectionPiece *p)` returns the DWARF pointer encoding selected by a CIE’s `R` augmentation, or the default absolute pointer encoding.
- `bool hasLSDA(const EhSectionPiece &p)` returns whether the CIE augmentation includes LSDA information.

## Control Flow

Other ELF components include this header and call the two helpers with an already split `EhSectionPiece`. The helpers delegate parsing to `EhFrame.cpp`, which reads the piece bytes in the context of the owning input section and reports diagnostics through that section’s `Ctx`.

## Dependencies

The header depends only on `lld/Common/LLVM.h` for common LLVM/lld types and forward declares `EhSectionPiece`. It does not include section, relocation, or DWARF headers, minimizing compile-time coupling for callers.

## Integration Points

The declarations are consumed by exception-frame synthetic section code and optimization passes that need CIE metadata. `ICF.cpp` relies on LSDA-aware frame iteration provided by exception-frame integration, while relocation and output-section code use FDE encoding information when interpreting or emitting unwind data.

## Risks

The interface assumes callers pass CIE-backed `EhSectionPiece` objects with valid ownership metadata. Since the return type for encodings is a raw byte, callers must interpret it using DWARF constants and target word size. Adding more `.eh_frame` queries here should preserve the small, parsing-focused boundary rather than leaking synthetic-section internals.

## Test and Build Signals

Build signals include successful inclusion from `.eh_frame` and optimization code without circular dependencies. Test signals include correct exception-frame merging, FDE encoding handling for multiple DWARF pointer encodings, LSDA-sensitive ICF behavior, and clean diagnostics for corrupt `.eh_frame` input.
