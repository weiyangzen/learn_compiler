# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/wasm/SymbolVendorWasm.cpp

## Purpose
Implements the WebAssembly symbol vendor. It locates an external wasm module containing debug information, opens it as debug info, and imports relevant DWARF sections into the original module.

## Important APIs/data structures
`SymbolVendorWasm` registers as plugin `WASM`. `CreateInstance` uses `ObjectFileWasm`, `GetExternalDebugInfoFileSpec`, `ModuleSpec`, `PluginManager::LocateExecutableSymbolFile`, `ObjectFile::FindPlugin`, and module/object section lists.

## Control flow
Creation exits unless the module is wasm and lacks embedded `.debug_info`. It builds a module spec from the wasm file and UUID, reads the `external_debug_info` custom-section path, asks symbol locators to resolve it, opens the resolved object file, marks it as debug info, copies a fixed set of DWARF sections into the module section list, adds the representation, and returns the vendor.

## Dependencies
Depends on LLDB's wasm object-file plugin, module/object/section APIs, target debug search paths, symbol locator plugins, host filesystem, and timer utilities.

## Integration points
Allows wasm modules with split debug info to reuse LLDB's standard symbol-file readers by presenting the external debug wasm object as a symbol representation.

## Risks
No external-debug-info custom section means no vendor. The fixed section list must track DWARF section support. The implementation returns null after allocating a vendor if section lists are missing, which is a small ownership/cleanup consideration in exceptional paths.

## Test/build signals
Tests should cover absent/present `external_debug_info`, relative and absolute path resolution through locators, UUID handling, external object open failures, and DWARF section replacement/addition.
