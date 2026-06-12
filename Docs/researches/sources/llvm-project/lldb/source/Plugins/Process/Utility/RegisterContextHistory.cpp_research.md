# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextHistory.cpp

## Purpose
Implements a synthetic one-register context for historical thread/frame entries, exposing a fixed PC value captured outside a live register context.

## Important APIs/data structures
Defines one `RegisterSet`, one `RegisterInfo` for `pc`, stores `m_pc_value`, and implements register/set enumeration, PC read, unsupported writes/checkpoints, and generic-PC conversion.

## Control flow
Construction initializes PC metadata using the supplied byte size and stores the supplied PC. `ReadRegister` returns `m_pc_value` for generic PC. All write and bulk operations return false.

## Dependencies
Depends on LLDB thread/register types, `RegisterValue`, and the paired header.

## Integration points
Used where LLDB represents historical execution entries that can report an instruction address but cannot expose mutable live registers.

## Risks
Only PC is available; callers expecting SP/FP/general registers must handle missing state. Manual allocation for the register index array is freed in the destructor.

## Test/build signals
Build signals include successful `RegisterContext` overrides. Runtime signals include historical stack/thread views showing the recorded PC and rejecting register writes.
