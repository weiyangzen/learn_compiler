# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/wasm/ObjectFileWasm.cpp

## Purpose
`ObjectFileWasm.cpp` implements LLDB's WebAssembly object-file reader. It validates Wasm module headers, decodes sections, creates LLDB sections for code/debug/name/data, parses name-section symbols, handles active/passive data segments, supports memory-backed modules, and reports external debug info references.

## Important APIs and Data Structures
Important methods are `Initialize`, `Terminate`, `CreateInstance`, `CreateMemoryInstance`, `GetModuleSpecifications`, `DecodeNextSection`, `DecodeSections`, `CreateSections`, `ParseSymtab`, `SetLoadAddress`, `ReadImageData`, `GetExternalDebugInfoFileSpec`, and dump helpers. Local structures include `WasmFunction`, `WasmSegment`, and `section_info` from the header. Parsing helpers include `GetULEB32`, `GetWasmString`, `GetWasmOffsetFromInitExpr`, `ValidateModuleHeader`, `ParseImports`, `ParseFunctions`, `ParseData`, and `ParseNames`.

## Control flow
Creation validates the Wasm magic/version and sets module architecture to `wasm32-unknown-unknown-wasm`. Section decoding starts after the fixed Wasm header and walks section id, payload length, and optional custom-section names. `CreateSections` builds sections from decoded metadata, then parses code, import, data, and name sections to produce function symbols and data-segment sections. `SetLoadAddress` encodes a Wasm module id in the high 32 bits and section offsets in the low 32 bits, setting load addresses for all sections. `ParseSymtab` transfers cached symbols to LLDB's symtab and finalizes it.

## Dependencies
The implementation depends on LLDB module, plugin, section, target, process, load-list, data-buffer, logging, and symbol APIs. It uses LLVM Wasm binary-format constants, file magic detection, endian helpers, checked arithmetic, formatting, and LLVM `DataExtractor`.

## Integration points
The plugin integrates with LLDB's object-file registry, module specs, section lists, target load addresses, symbol tables, and external debug-info lookup. It is designed around Wasm DWARF semantics where code addresses are offsets within the code section.

## Risks
Section-header reads use a fixed 1024-byte buffer, so very large custom-section name encodings could fail. Extended init expressions are skipped and produce invalid offsets for active data segments. Non-zero memory indices are not supported for data segments. Name parsing has a likely indexing hazard: data segment names check `*idx` but assign `segments[i].name`. Wasm64 is not represented; address size is wasm32.

## Test/Build Signals
Tests should cover valid/invalid headers, file-backed and memory-backed modules, section decoding, custom debug sections, code function parsing with local declarations, imports shifting function indices, name-section function symbols, data segment sections for active/passive data, unsupported memory indices, external debug info custom sections, and load-address encoding.
