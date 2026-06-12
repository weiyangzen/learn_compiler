# Research: sources/llvm-project/lldb/include/lldb/Target/DynamicRegisterInfo.h

## Purpose
`DynamicRegisterInfo.h` defines a mutable register-description container used when register layouts are discovered or synthesized at runtime rather than compiled into a fixed table.

## Important APIs/Data Structures
`DynamicRegisterInfo::Register` captures names, set name, byte size/offset, encoding, format, DWARF/EH-frame/generic/remote numbers, value registers, invalidation registers, value register offsets, and optional `RegisterFlags`. The class owns vectors of `RegisterInfo`, `RegisterSet`, register-set membership, names, value/invalidation maps, and offset maps.

Important methods include `Create`, `SetRegisterInfo`, `GetNumRegisters`, `GetNumRegisterSets`, `GetRegisterDataByteSize`, `GetRegisterInfoAtIndex`, `GetRegisterSet`, `GetRegisterSetIndexByName`, `ConvertRegisterKindToRegisterNumber`, `GetRegisterInfo`, `Dump`, `Clear`, `IsReconfigurable`, `ConfigureOffsets`, `Finalize`, and `registers()` iterator ranges. `addSupplementaryRegister` appends a register definition.

## Control Flow
Register descriptions can be loaded from structured data or a vector of `Register` objects. Finalization converts dynamic descriptions into LLDB `RegisterInfo` and register-set structures, configures byte offsets, and builds lookup maps. Slice and composite registers compute offsets with byte-order-sensitive helpers.

## Dependencies
The header depends on `RegisterFlags`, `ConstString`, `StructuredData`, LLDB private types, plus standard `map` and `vector`.

## Integration Points
It is used by ABI register augmentation, remote debugging register XML processing, register contexts, and plugins that expose architecture-specific or target-provided register layouts.

## Risks
Incorrect byte offsets, register aliases, or invalidate lists produce stale or corrupt register values. Endianness affects slice/composite offset calculation. Reconfiguration after finalization is intentionally controlled and must respect `IsReconfigurable`.

## Test/Build Signals
Tests should parse structured register dictionaries, validate register-set membership, convert register kinds, verify composite/slice offsets for both byte orders, and ensure `Dump`/iterator access sees finalized registers.
