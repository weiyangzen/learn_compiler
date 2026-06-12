# Research: sources/llvm-project/bolt/lib/Core/Exceptions.cpp

## Purpose

This file handles C++ exception metadata for BOLT. It parses LSDA records from `.gcc_except_table`, annotates throwing call instructions with landing-pad/action metadata, reconstructs call-site ranges after CFG/layout changes, extracts CFI state from `.eh_frame`, generates `.eh_frame_hdr`, and provides a lightweight parser for patching CIE/FDE encoded pointers.

## Important APIs and Data Structures

- `BinaryFunction::parseLSDA` decodes LSDA headers, call-site tables, action/type tables, and annotates calls as invokes.
- `BinaryFunction::updateEHRanges` rebuilds `CallSite` ranges from CFG-finalized instructions and EH annotations.
- `CFIReaderWriter::CFIReaderWriter` indexes FDEs by initial location.
- `CFIReaderWriter::fillCFIInfoFor` translates CIE/FDE CFI instructions into `MCCFIInstruction` records on a `BinaryFunction`.
- `CFIReaderWriter::generateEHFrameHeader` creates the binary `.eh_frame_hdr` table.
- `EHFrameParser::parse`, `parseCIE`, and `parseFDE` walk raw EH frame data and invoke a patcher callback for personality, initial-location, and LSDA pointers.
- Key metadata includes LSDA action/type/index tables, landing-pad labels, GNU args size, personality encoding/address, and AArch64 RA-state annotations.

## Control Flow

`parseLSDA` exits early if the function has no LSDA, otherwise it decodes LPStart, type encoding, call-site encoding, and call-site table bounds. For each call-site row it computes real landing-pad addresses, creates or reuses landing-pad symbols, marks calls in the protected range with EH info, and scans action chains to determine the used type table and type-index table extents. It then slices the original LSDA data that can be reused during rewriting.

`updateEHRanges` runs after CFG finalization. It walks each function fragment, tracks the active EH handler, starts ranges at instruction labels, closes ranges when handler state changes or a no-throw gap begins, and records final call sites ending at fragment end labels. `fillCFIInfoFor` finds the FDE for a function and decodes linked CIE plus FDE instructions into BOLT CFI state, with special handling for AArch64 pointer-authentication RA state.

## Dependencies

The file depends on `BinaryFunction`, `BinaryContext`, `MCPlusBuilder` EH annotations, LLVM DWARF constants and frame parsing classes, `DWARFDataExtractor`, LEB128 utilities, endian helpers, and command-line options `-print-exceptions` and `-verbosity`.

## Integration Points

Instruction annotations created here are read by `MCPlusBuilder::getEHInfo` and later emission code. Landing-pad labels integrate with `BinaryFunction` label maps and fragment handling. Interprocedural landing pads trigger `BinaryContext` fragment-reference processing and may cause fragments to be skipped. `.eh_frame_hdr` generation merges new FDEs with old FDEs for functions BOLT did not rewrite. The parser patch callback lets relocation/rewriting logic update encoded EH pointers without fully owning frame semantics.

## Risks

LSDA parsing assumes exception ranges point to known instructions and contains assertions for several malformed states. Landing pads outside the current function are only supported when they resolve to related fragments; otherwise assertions or skip paths occur. Several CFI opcodes are explicitly unimplemented and cause `fillCFIInfoFor` to return false. `.eh_frame_hdr` uses signed 32-bit relative offsets, so very distant sections would assert. AArch64 RA-state handling relies on instruction offsets being annotatable except for offset zero, which uses an initial-state fallback.

## Test and Build Signals

Tests should include functions with empty LSDA, cleanup-only actions, catch/filter action chains, landing pads in split fragments, no-throw gaps between throwing calls, and changed EH handlers within one fragment. CFI tests should cover common CFA opcodes, expression escapes, GNU args size, personality/LSDA encodings, AArch64 negate/remember/restore RA state, and `.eh_frame_hdr` preservation of old FDEs for untouched functions. `-print-exceptions` provides useful parse diagnostics.
