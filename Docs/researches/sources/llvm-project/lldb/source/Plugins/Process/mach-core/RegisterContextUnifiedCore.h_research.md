# Research: sources/llvm-project/lldb/source/Plugins/Process/mach-core/RegisterContextUnifiedCore.h

## Purpose
Declares `RegisterContextUnifiedCore`, a Mach core register context combining object-file thread registers with metadata-provided registers.

## Important APIs/data structures
- Inherits from `RegisterContext` and overrides register count/info/set queries plus `ReadRegister` and `WriteRegister`.
- Constructor accepts the owning `Thread`, concrete frame index, core thread register context, and metadata thread-register object.
- Internal storage includes `m_register_sets`, `m_register_infos`, `m_regset_regnum_collection`, and `m_register_data`.

## Control flow
The class is constructed once for a Mach core thread's zeroth frame and then serves immutable register metadata and values. Invalidating registers is a no-op, and writes are rejected by the implementation.

## Dependencies
Depends on LLDB `RegisterContext`, `RegisterInfo`, `RegisterSet`, `StructuredData`, `ConstString`, and register enumerations/private LLDB types.

## Integration points
Used by `ThreadMachCore::CreateRegisterContextForFrame` after it reads `LC_THREAD` register state and core-file process metadata. Its output feeds normal LLDB stack, register, and stop-info workflows.

## Risks
The object owns arrays pointed to by `RegisterSet::registers`; vector reallocation patterns must keep those pointers stable after construction. Consumers should treat the register context as immutable. Metadata shape changes in object-file producers can make the merge silently fall back to LC_THREAD-only state.

## Test/build signals
Compilation through `lldbPluginProcessMachCore` checks API compatibility. Behavioral signals are register display and unwinding from Mach core files with and without metadata register extensions.
