# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/SectionMemoryManager.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/SectionMemoryManager.h`
- Purpose: stock section-based `RTDyldMemoryManager` for MCJIT/RuntimeDyld that allocates code/RO-data/RW-data memory and later applies permissions.
- Extensibility: nested `MemoryMapper` abstracts OS page allocation/protection/release; constructor can take a custom mapper or default to an internal one.
- Allocation model: separate `MemoryGroup`s for code, RO data, and RW data track `AllocatedMem`, `PendingMem`, `FreeMem`, and a `Near` block for locality-sensitive allocations.
- Important APIs: `needsToReserveAllocationSpace`, `reserveAllocationSpace`, `allocateCodeSection`, `allocateDataSection`, `finalizeMemory`, `invalidateInstructionCache`.
- ABI/tooling relevance: `reserveAllocationSpace` is explicitly for contiguous preallocation, notably to satisfy ARM offset constraints.
- Dependencies: `RTDyldMemoryManager`, `sys::MemoryBlock`, `SmallVector`, `Align`.
- Integration role: this is the default practical memory manager many JIT clients use instead of writing a custom `RuntimeDyld::MemoryManager`.
- Risks/study notes: all sections are initially RW and only become executable/safely protected at finalization time; pending/free bookkeeping is nontrivial, especially when reserve-allocation mode forbids fallback system allocations.
