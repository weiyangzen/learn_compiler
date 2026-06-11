# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldImpl.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldImpl.h`
- Purpose: base implementation for runtime dynamic linkers across object formats. It owns section allocation state, symbol/relocation tables, error handling, and generic object-loading logic.
- Important symbols/configuration: `SectionEntry` models emitted sections with host address, target load address, stub space, allocation size, and original object address; `RelocationEntry` is the internal relocation record; `RelocationValueRef` represents a symbol/section target; `SymbolTableEntry` stores section/offset/flags.
- Dependencies: `RTDyldMemoryManager`, `RuntimeDyld`, `ObjectFile`, `JITSymbolResolver`, `JITSymbolFlags`, endianness utilities, `Triple`, `Mutex`, and LLVM ADTs.
- Integration role: subclasses override `resolveRelocation`, `processRelocationRef`, `isCompatibleFile`, and optionally symbol/GOT/stub hooks. Generic loading, section emission, external symbol resolution, address remapping, and relocation-list replay are centralized here.
- Risks: the class relies on stable section references (`std::deque<SectionEntry>`), deferred relocation lists, and coarse locking. Small mistakes in `SectionID` usage, addend interpretation, or endianness helpers can corrupt emitted code globally.
- Study notes: this header is the main abstraction boundary. Understand `Sections`, `Relocations`, `ExternalSymbolRelocations`, and `StubMap` first, then read format-specific subclasses as thin specializations over this framework.
