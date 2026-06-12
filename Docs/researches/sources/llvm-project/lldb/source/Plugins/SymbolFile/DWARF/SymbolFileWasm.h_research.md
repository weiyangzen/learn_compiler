# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileWasm.h

## Purpose
`SymbolFileWasm.h` declares the WebAssembly-specific DWARF symbol-file subclass. Its role is to specialize vendor DWARF opcode handling for Wasm location expressions while retaining the general `SymbolFileDWARF` implementation.

## Important APIs/data structures
`SymbolFileWasm` derives from `SymbolFileDWARF`. It declares a constructor taking an object file and DWO section list, a virtual destructor, and overrides for `GetVendorDWARFOpcodeSize` and `ParseVendorDWARFOpcode`.

## Control flow
Normal DWARF parsing is inherited. When the DWARF expression evaluator sees a vendor opcode, it calls into these overrides to size and evaluate Wasm-specific location operations.

## Dependencies
The header depends on `SymbolFileDWARF.h` and inherited LLDB types such as `DataExtractor`, `RegisterContext`, `RegisterKind`, and `Value`.

## Integration points
It is selected by DWARF symbol-file creation for WebAssembly objects and plugs into LLDB's generic DWARF expression evaluation mechanism.

## Risks
The class surface is intentionally small, so any additional Wasm-specific DWARF behavior must either fit through vendor opcode hooks or require broader `SymbolFileDWARF` changes. Incorrect selection of this subclass would leave `DW_OP_WASM_location` unsupported.

## Test/build signals
Build signals are successful compilation with the DWARF plugin. Runtime validation should confirm `DW_OP_WASM_location` expressions are routed through this subclass and evaluate against Wasm virtual registers.
