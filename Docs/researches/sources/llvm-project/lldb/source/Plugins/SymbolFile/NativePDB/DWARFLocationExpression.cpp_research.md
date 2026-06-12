# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/DWARFLocationExpression.cpp

## Purpose
`DWARFLocationExpression.cpp` translates CodeView/PDB variable-location descriptions into LLDB `DWARFExpression` objects. This lets NativePDB reuse LLDB's DWARF expression evaluation machinery for registers, frame-relative storage, globals, constants, and composite enregistered values.

## Important APIs/data structures
Public functions include `MakeEnregisteredLocationExpression`, `MakeRegRelLocationExpression`, `MakeRegRelIndirLocationExpression`, `MakeVFrameRelLocationExpression`, `MakeVFrameRelIndirLocationExpression`, `MakeGlobalLocationExpression`, `MakeConstantLocationExpression`, and `MakeEnregisteredLocationExpressionForComposite`.

Helper logic chooses LLDB or generic register kinds, emits `DW_OP_reg*`, `DW_OP_breg*`, `DW_OP_deref`, `DW_OP_consts`, `DW_OP_plus`, `DW_OP_addr`, and `DW_OP_piece`, and constructs `DWARFExpression` objects from binary streams.

## Control flow
All expression builders route through `MakeLocationExpressionInternal`, which derives byte order and address size from the module architecture, asks a writer callback to emit bytes, wraps them in a `DataExtractor`, and sets the register kind. Register-based helpers emit direct or base-register DWARF ops, optionally followed by dereference and offset arithmetic. VFrame helpers translate FPO programs to DWARF expression bytes and add offsets. Global helpers resolve section IDs to file addresses. Constant helpers serialize integral values according to type size and signedness.

## Dependencies
The implementation depends on LLDB `DWARFExpression`, `Module`, `SectionList`, `ArchSpec`, `DataBufferHeap`, `StreamBuffer`, LLVM DWARF opcodes, CodeView type deserialization, PDB TPI streams, endian helpers, `PdbUtil`, `CodeViewRegisterMapping`, and `PdbFPOProgramToDWARFExpression`.

## Integration points
`PdbUtil::GetVariableLocationInfo` calls these builders for CodeView local/global variable records. The expressions integrate with LLDB variable evaluation, register contexts, and module section lists.

## Risks
Unsupported register mappings produce empty expressions. VFrame handling depends on successful FPO translation and `$T0` semantics. `MakeConstantLocationExpression` serializes up to 64-bit storage through a local union, so very large integral constants need careful review. Composite expression correctness depends on accurate member offsets and register sizes.

## Test/build signals
Tests should cover register, register-relative, indirect, VFrame-relative, global-address, enum/integral constant, and multi-register composite locations on supported architectures. Failure cases include invalid byte order/address size, missing sections, unsupported registers, and non-integral constants.
