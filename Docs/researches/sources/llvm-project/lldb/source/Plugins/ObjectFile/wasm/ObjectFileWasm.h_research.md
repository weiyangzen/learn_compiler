# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/wasm/ObjectFileWasm.h

## Purpose
This header declares LLDB's WebAssembly object-file plugin class. It defines the object-file protocol for wasm32 modules and helper APIs for section decoding and external debug info discovery.

## Important APIs and Data Structures
`ObjectFileWasm` derives from `ObjectFile` in namespace `lldb_private::wasm`. It declares plugin lifecycle, file and memory factories, module-spec discovery, RTTI support, object-file overrides, load-address handling, base-address behavior, and `GetExternalDebugInfoFileSpec`. Private state includes decoded `section_info` entries, imported-function count, cached symbols, architecture, and UUID.

## Control flow
Instances are created after header validation. Section decoding happens lazily, populating `m_sect_infos`; section creation uses that data to build LLDB sections and cached symbols; `ParseSymtab` later transfers symbols into the object symtab. Load-address setup maps Wasm section offsets into a VM-specific 64-bit address scheme.

## Dependencies
The header depends on LLDB `ObjectFile`, `ArchSpec`, `FileSpec`, `DataExtractor`, `SectionList`, and symbol-related types, plus `std::optional`.

## Integration points
The class integrates with LLDB plugin management, module specification scanning, target section loading, external debug info lookup, and DWARF-over-Wasm section handling.

## Risks
The plugin reports `eTypeSharedLibrary` and non-executable semantics that differ from native binaries. `IsStripped` is tied to external debug info presence. `GetBaseAddress` returns a raw memory address for in-memory objects but zero otherwise, which consumers must interpret in Wasm context.

## Test/Build Signals
Compile-time signals include `ObjectFile` override compatibility and namespace linkage. Runtime signals include successful module creation, section decoding, symbol population, external debug info lookup, and correct target load addresses for Wasm code sections.
