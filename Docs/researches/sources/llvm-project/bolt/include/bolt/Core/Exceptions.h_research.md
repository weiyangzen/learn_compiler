# Research: sources/llvm-project/bolt/include/bolt/Core/Exceptions.h

## Purpose
`Exceptions.h` declares helpers for reading, preserving, patching, and regenerating C++ exception handling frame information. It focuses on CFI extraction for `BinaryFunction` objects, `.eh_frame_hdr` generation, and lightweight parsing of external references inside `.eh_frame`.

## Important APIs and Data Structures
`CFIReaderWriter` wraps a `BinaryContext`, parsed `DWARFDebugFrame`, and an `FDEsMap` keyed by address. Its main APIs are `fillCFIInfoFor`, `generateEHFrameHeader`, and `getFDEs`.

`EHFrameParser` provides a static `parse` entry point that takes a `DWARFDataExtractor`, the `.eh_frame` load address, and a `PatcherCallbackTy`. It tracks CIE metadata in `CIEInfo`, including FDE pointer encoding, LSDA pointer encoding, and augmentation string. Private parsing methods split CIE, FDE, and top-level frame traversal.

## Control Flow
`CFIReaderWriter` is initialized from an existing `.eh_frame`, records FDEs, and can fill CFI state for a function. When output `.eh_frame` is regenerated, `generateEHFrameHeader` combines FDEs from the new frame with other entries from the old frame. `EHFrameParser::parse` walks frame structures, records CIE encodings, then invokes the callback for address-bearing fields that need patching if original frame data is preserved while code addresses change.

## Dependencies
The header depends on LLVM DWARF frame and data extraction types, `Error`, `DenseMap`, and BOLT `BinaryContext` and `BinaryFunction`.

## Integration Points
Exception frame handling integrates with binary disassembly, CFI instruction attachment to `BinaryFunction`, final function emission, and non-relocation mode patching. `MCPlusBuilder` annotations for EH landing pads/actions are complementary instruction-level metadata, while this file handles frame-section-level data.

## Risks
The parser intentionally handles only address references rather than the entire DWARF frame grammar, so new augmentation encodings can be missed. Incorrect pointer encoding interpretation can patch the wrong bytes or compute invalid relative addresses. Mixing old and new `.eh_frame` entries for header generation requires consistent FDE ownership and address sorting.

## Test and Build Signals
Signals include exception-handling execution tests after BOLT rewriting, `.eh_frame_hdr` validation, `readelf --debug-dump=frames`, and unwind/backtrace tests. Build risks include LLVM `DWARFDebugFrame`, `dwarf::FDE`, or `DWARFDataExtractor` API changes.
