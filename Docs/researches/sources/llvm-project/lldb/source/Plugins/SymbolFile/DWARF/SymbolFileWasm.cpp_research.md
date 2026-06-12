# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileWasm.cpp

## Purpose
`SymbolFileWasm.cpp` implements a WebAssembly-specific `SymbolFileDWARF` subclass that understands the vendor DWARF opcode `DW_OP_WASM_location`. It allows LLDB to evaluate WebAssembly locals, globals, and operand-stack locations as virtual registers.

## Important APIs/data structures
`SymbolFileWasm` overrides `GetVendorDWARFOpcodeSize` and `ParseVendorDWARFOpcode`. The opcode parser recognizes wasm location tags `0` local, `1` global fixed, `2` operand stack, and `3` global reloc. It maps them to LLDB wasm virtual-register tags via `GetWasmRegister`, then reads the register value into a `Value` with `DWARFExpression::ReadRegisterValueAsScalar`.

## Control flow
Sizing rejects any opcode other than `DW_OP_WASM_location`. It then reads a sub-opcode and advances by ULEB128 or U32 payload size depending on the location kind. Parsing mirrors the same sub-opcode handling, computes the virtual register number, reads from the active `RegisterContext`, logs errors on failure, and pushes the scalar value on the DWARF expression stack.

## Dependencies
The implementation depends on `SymbolFileWasm.h`, `SymbolFileDWARF`, LLDB `DWARFExpression`, `RegisterContext`, `Value`, `DataExtractor`, WebAssembly virtual-register helpers in `Utility/WasmVirtualRegisters.h`, and DWARF logging via `LogChannelDWARF`/`LLDBLog`.

## Integration points
It integrates with LLDB's DWARF expression evaluator through the vendor opcode hooks and with the WebAssembly process/register model through virtual register tags for locals, globals, and operand-stack slots.

## Risks
Unsupported or malformed wasm sub-opcodes return invalid size or false parse results, which can make variable locations unavailable. Correctness depends on `GetWasmRegister` matching the process plugin's virtual-register numbering. Global reloc uses a fixed U32 payload while the other forms use ULEB128, so producer/consumer mismatch would desynchronize expression parsing.

## Test/build signals
Tests should evaluate Wasm variables located in locals, globals, operand stack slots, and relocated globals. Negative tests should include unknown wasm location sub-opcodes and register-read failures that trigger DWARF debug-info logging.
