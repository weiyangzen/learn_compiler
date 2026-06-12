# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/DisassembleRequestHandler.cpp

## Purpose
Implements DAP `disassemble`, converting LLDB instructions into protocol disassembly rows.

## Important APIs/data structures
Uses `DisassembleArguments`, `DisassembleResponseBody`, `DisassembledInstruction`, `SBAddress`, `SBInstructionList`, `SBInstruction`, symbols, line entries, and DAP source resolution.

## Control flow
Validates memory reference, calculates a start address from byte and instruction offsets, handles fixed and variable-width instruction sets, reads instructions, converts bytes/mnemonic/operands/comments/source locations, and pads missing rows with invalid instructions.

## Dependencies
Depends on `DAP`, `DAPError`, `JSONUtils`, `LLDBUtils`, protocol utilities/types, LLDB address/instruction/line APIs, and LLVM formatting/string helpers.

## Integration points
Uses `DAP::ResolveSource` to tie disassembly back to source and source references used by breakpoint location handling.

## Risks
Negative offsets on variable-width instruction sets rely on symbol boundaries and can be approximate. Address equality has a workaround because disassembly may produce addresses from different sections.

## Test/build signals
Tests should cover invalid memory references, symbol-resolved output, negative/positive instruction offsets, variable opcode sizes, source location attachment, and padding behavior.
