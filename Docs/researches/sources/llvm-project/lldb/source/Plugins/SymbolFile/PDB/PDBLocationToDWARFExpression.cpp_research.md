# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/PDB/PDBLocationToDWARFExpression.cpp

## Purpose

This file converts PDB data-symbol location information into LLDB `DWARFExpression` objects. It supports static/TLS addresses, register-relative locals, enregistered values, constants, and PDB VFRAME frame-pointer programs by translating them into DWARF expression bytecode or constant data.

## Important APIs/data structures

- `ConvertPDBLocationToDWARFExpression` is the exported conversion function.
- `GetCorrespondingFrameData` scans PDB frame data and finds a frame whose address range intersects the variable's valid ranges.
- `EmitVFrameEvaluationDWARFExpression` delegates FPO/VFrame program translation to `TranslateFPOProgramToDWARFExpression`.
- `StreamBuffer<32>` accumulates DWARF opcodes with the module's byte order.
- The output `is_constant` flag distinguishes raw constant data from executable DWARF bytecode.
- Register numbering is translated from CodeView IDs through native PDB `GetLLDBRegisterNumber`.

## Control flow

Conversion begins by validating the module, architecture byte order, and address size. It then switches on `PDBSymbolData::getLocationType()`.

For `Static` and `TLS`, it emits `DW_OP_addr` using the module section list plus PDB section/offset and marks the result non-constant. For `RegRel`, it handles VFRAME specially: if matching frame data has an FPO program that can be translated, it emits that evaluation plus the symbol offset; otherwise it falls back to the generic frame pointer. Non-VFRAME register-relative symbols emit `DW_OP_breg*`. For `Enregistered`, it emits `DW_OP_reg*`. For `Constant`, it writes the raw variant value bytes and leaves `is_constant` true. Unsupported or invalid cases return an empty `DWARFExpression`.

## Dependencies

- LLDB core expression/location pieces: `DWARFExpression`, `dwarf` opcodes, `Module`, `SectionList`, `Variable::RangeList`, `DataBufferHeap`, `StreamBuffer`, and architecture metadata.
- LLVM PDB APIs: `IPDBSession`, `IPDBFrameData`, and `PDBSymbolData`.
- Native PDB helpers: `CodeViewRegisterMapping.h` and `PdbFPOProgramToDWARFExpression.h`.

## Integration points

- Used by the PDB symbol-file plugin when materializing variable locations.
- Shares register mapping and FPO program translation with native PDB code.
- Consumes LLDB variable ranges so VFRAME translation can select the frame data corresponding to a variable's scope.
- Produces standard LLDB `DWARFExpression` objects so downstream variable evaluation can use the same evaluator as DWARF-backed debug info.

## Risks

- VFRAME support depends on intersecting frame-data ranges; if ranges are incomplete or frame data is missing, the fallback generic frame pointer may be less accurate.
- Static/TLS conversion assumes the module section list can map PDB section IDs to file addresses.
- Constant conversion writes the raw `Variant::Value` storage rather than type-normalized data, so consumers must interpret it consistently.
- Unsupported location types silently produce an empty expression.
- Register mapping failures return empty expressions for otherwise valid symbols on unsupported architectures or registers.

## Test/build signals

- Build signals include successful linkage against native PDB register/FPO helpers and LLDB DWARF expression utilities.
- Tests should cover static globals, TLS variables, register-relative locals, enregistered locals, constants, VFRAME locals with frame-data FPO programs, unknown registers, and invalid section mappings.
- Architecture coverage should include x86 and x64 at minimum because CodeView register mappings and FPO behavior differ.
