# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextMemory.cpp

## Purpose
Implements a register context backed by a contiguous memory block described by `DynamicRegisterInfo`.

## Important APIs/data structures
Important fields are `m_reg_infos`, `m_reg_valid`, `m_data`, `m_reg_data`, and `m_reg_data_addr`. APIs expose register/set metadata, kind conversion, single register read/write, all-register memory transfer, and `SetAllRegisterData`.

## Control flow
Construction sizes a heap buffer from dynamic register metadata and marks per-register validity. Reads lazily call `ReadAllRegisterValues` when a register is invalid, then decode bytes via `RegisterValue::SetValueFromData`. Writes compute the register address from base plus byte offset and use `WriteRegisterValueToMemory`; bulk transfer calls `Process::ReadMemory` or `WriteMemory`.

## Dependencies
Depends on the paired header, `DynamicRegisterInfo`, `Process`, `Thread`, `DataBufferHeap`, `DataExtractor`, `RegisterValue`, and `Status`.

## Integration points
Used by OS plugins or synthetic thread contexts where saved registers live in target memory as a contiguous block.

## Risks
The implementation assumes all registers are contiguous and byte offsets are valid for the backing memory. `ReadRegister` indexes `m_reg_valid` by LLDB register number without a local null or bounds check on `reg_info`.

## Test/build signals
Build signals include override compatibility. Runtime signals include complete memory reads/writes of the register block, correct dynamic metadata lookup, and expression checkpoint behavior for memory-backed threads.
