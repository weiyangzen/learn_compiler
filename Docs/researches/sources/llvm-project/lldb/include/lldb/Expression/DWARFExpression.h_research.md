# Research: sources/llvm-project/lldb/include/lldb/Expression/DWARFExpression.h

## Purpose
Encapsulates and evaluates a single DWARF location expression bytecode stream.

## Important APIs/Data Structures
`DWARFExpression` stores opcode bytes in a `DataExtractor` and a register kind. `Stack` is `std::vector<Value>`. `Delegate` supplies DWARF-unit context such as version, base address, address size, DIE bit size/sign, `.debug_addr` reads, and vendor opcode parsing. APIs include validity checks, `GetLocation_DW_OP_addr`, address updating, constant-value update, TLS detection/linking, `Evaluate`, expression data extraction, dumping, operand matching, and register-to-scalar reading.

## Control Flow
Evaluation receives execution/register/module context, opcode bytes, DWARF delegate, initial/object values, and register kind. The interpreter processes DWARF operations into `Value` stack results and returns either a value or an LLVM error.

## Dependencies
Uses `Address`, `Disassembler`, Core DWARF constants, `DataExtractor`, `Scalar`, `Status`, `Value`, `RegisterContext`, `ExecutionContext`, `ABI`, LLVM DWARF location expression support, and LLVM errors.

## Integration Points
Variable location resolution, debug-info expression interpretation, stack-frame reconstruction, and static expression evaluation rely on this interface.

## Risks
DWARF version/address-size context must be correct. Vendor opcodes, TLS linking, and register numbering are target-specific and error-prone.

## Test/Build Signals
Tests should cover DW_OP_addr/addrx, register reads, stack operations, constants, TLS relocation, malformed bytecode, vendor opcode delegation, and dump output.
