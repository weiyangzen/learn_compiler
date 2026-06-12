# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/wasm/SymbolVendorWasm.h

## Purpose
Declares the WebAssembly symbol vendor plugin class.

## Important APIs/data structures
`SymbolVendorWasm` lives in `lldb_private::wasm`, inherits `SymbolVendor`, defines plugin name `WASM`, and declares constructor, lifecycle, description, and factory methods.

## Control flow
The plugin manager invokes `CreateInstance` for candidate modules; implementation validates wasm format and external debug-info metadata.

## Dependencies
Includes LLDB `SymbolVendor` and private declarations. Implementation depends on `ObjectFileWasm` and symbol locators.

## Integration points
Registered as a symbol vendor for wasm modules with external debug information.

## Risks
Namespace placement matters for callers and registration. The plugin only handles external debug files and does not replace embedded-debug handling.

## Test/build signals
Header compilation validates namespace and factory signatures. Runtime tests should confirm plugin name and wasm-only selection.
