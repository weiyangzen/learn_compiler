# Research: sources/llvm-project/lld/MachO/Arch/ARM64Common.h

## Purpose
Declares the shared ARM64 target base and inline instruction patching helpers used by both ARM64 and ARM64_32 Mach-O backends. It centralizes page, branch, stub-helper, and Objective-C stub encoding logic.

## Important APIs and Data Structures
`ARM64Common` derives from `TargetInfo` and overrides embedded-addend extraction, relocation application, GOT-load relaxation, page size, and DTrace handling. Inline helpers include `bitField()`, `encodeBranch26()`, `encodePage21()`, `encodePageOff12()`, `pageBits()`, `writeStub()`, `writeStubHelperHeader()`, `writeStubHelperEntry()`, `writeObjCMsgSendFastStub()`, and `writeObjCMsgSendSmallStub()`.

## Control Flow
Target-specific files supply instruction templates. The helpers compute PC page bases, range-check immediates with `checkInt()`, check page-offset load/store alignment, and write little-endian patched instructions into output buffers. Stub helpers resolve synthetic-section addresses such as `in.stubs`, `in.stubHelper`, `in.imageLoaderCache`, and GOT indices. Objective-C helpers patch selector references and either GOT-based `_objc_msgSend` loads or direct branch targets.

## Dependencies
Includes input files, symbols, synthetic sections, `Target.h`, and Mach-O constants. It relies on linker globals `in`, `target`, and diagnostic types such as `Relocation` and `SymbolDiagnostic`.

## Integration Points
`ARM64.cpp` and `ARM64_32.cpp` pass their instruction arrays into these helpers. `ARM64Common.cpp` calls the relocation encoders. ICF and thunk code depend indirectly on these encoders through target-specific thunk population.

## Risks
The helpers assume ARM64 instruction template bits have zeroed immediates and compatible opcodes. `pageBits()` masks to 4 KiB pages for relocation semantics even though `getPageSize()` reports a 16 KiB runtime page size. `encodePageOff12()` must identify scaled load/store forms correctly or it can either miss alignment errors or encode the wrong immediate field.

## Test and Build Signals
Header-only behavior is exercised by ARM64 and ARM64_32 link tests for stubs, stub helpers, Objective-C stubs, relocation overflow diagnostics, pageoff alignment, and branch thunk generation.
