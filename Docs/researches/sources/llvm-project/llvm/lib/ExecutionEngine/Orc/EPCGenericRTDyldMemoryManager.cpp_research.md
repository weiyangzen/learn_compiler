# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCGenericRTDyldMemoryManager.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCGenericRTDyldMemoryManager.cpp`
Implements the older `RuntimeDyld` memory manager flavor over EPC, including reservation, section staging, EH-frame registration actions, and final remote initialization. Important entry points are `reserveAllocationSpace`, `allocateCodeSection`, `allocateDataSection`, `notifyObjectLoaded`, `finalizeMemory`, and `mapAllocsToRemoteAddrs`; it batches code/RO/RW content into three remote segments and attaches register/deregister EH-frame wrapper actions to the finalize request. Visible risks are significant: the destructor appears to call the `ReleaseSignature` using `SAs.Reserve` rather than `SAs.Release`, EH-frame tracking is string/error based and late, and the visible file does not show `FinalizedAllocs` being populated before destructor-time release, so this path deserves extra verification if used.
