# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/XCOFF/ObjectFileXCOFF.h

## Purpose
This header declares `ObjectFileXCOFF`, LLDB's generic XCOFF object-file reader. It provides the object-file protocol and wraps LLVM's XCOFF object representation.

## Important APIs and Data Structures
The class exposes plugin registration, file and memory factory methods, module-spec discovery, magic-byte detection, object-file protocol overrides, and constructors for file-backed and memory-backed data. Private helpers include `CreateBinary`, templated `CreateSectionsWithBitness`, `MapFileDataWritable`, and `XCOFF32`/`XCOFF64` traits. The main cached object is `std::unique_ptr<llvm::object::XCOFFObjectFile> m_binary`.

## Control flow
Callers create the object through `CreateInstance`, which validates magic, creates the LLVM object, parses the header, and then services section/symbol/architecture queries lazily. Section creation dispatches by bitness through the traits.

## Dependencies
The header depends on LLDB `ObjectFile`, `ArchSpec`, `FileSpec`, `UUID`, and LLVM `XCOFFObjectFile` declarations. It uses standard integer and vector headers.

## Integration points
The class integrates with LLDB's object-file plugin registry and symbol/section systems. It delegates binary-format details to LLVM's object library.

## Risks
Some protocol methods are intentionally minimal in the implementation, including memory instances, UUID, dependencies, address class, and dump. Consumers should expect partial XCOFF support rather than full parity with ELF/Mach-O/PE.

## Test/Build Signals
Compile-time signals are `ObjectFile` virtual conformance and LLVM XCOFF type availability. Runtime tests should validate plugin creation, module specs, header parsing, section creation by bitness, and symbol table population.
