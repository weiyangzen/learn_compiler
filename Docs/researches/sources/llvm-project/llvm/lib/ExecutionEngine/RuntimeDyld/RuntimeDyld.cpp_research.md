# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyld.cpp

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyld.cpp`
Purpose: implements the object-format-agnostic RuntimeDyld core: section loading orchestration, symbol table construction, relocation scheduling, memory sizing, async finalization, and public façade methods.

Important symbols/configuration:
- `RuntimeDyldImpl::loadObjectImpl` is the main pipeline:
  - capture arch/endian/MIPS ABI
  - reserve allocation space if needed
  - compute weak/common symbol responsibility
  - parse symbols into `GlobalSymbolTable`
  - allocate common symbols
  - parse relocations per section, building stubs when backends request them
  - optionally process non-required sections
  - call `finalizeLoad`
- `computeTotalAllocSize` classifies sections into code/RO/RW/TLS and accounts for padding, stubs, `.eh_frame`, GOT, common symbols, and a 64-byte IFunc resolver reserve.
- `resolveExternalSymbols` loops until all unresolved external relocations are satisfied, using `JITSymbolResolver::lookup`.
- `finalizeAsync` performs async resolution, local relocation application, EH-frame registration, and memory finalization.
- Public `RuntimeDyld` lazily instantiates a single backend (`ELF`, `MachO`, `COFF`) based on the first object loaded.

Dependencies/integration:
- Relies on `RuntimeDyldCOFF/ELF/MachO` subclasses for object-format and arch-specific relocation details.
- Uses `RuntimeDyld::MemoryManager` for allocation and permission finalization.
- Exposes ORC bridge entrypoint `jitLinkForORC`.

Risks:
- `RuntimeDyld` comment notes a design hazard: one memory manager may be shared across multiple backend impl instances, which can interact badly with page permissions.
- Many error paths still convert to strings or fatal errors; error handling is partly transitional.
- Backend choice is sticky after first load; incompatible subsequent objects fatal-error.
- Stub reverse lookup for unnamed stubs linearly scans `GlobalSymbolTable`.

Study notes:
- Best file for understanding subsystem control flow.
- Key abstractions to track while reading backends: `SectionEntry`, `RelocationEntry`, `GlobalSymbolTable`, `ExternalSymbolRelocations`, `ProcessAllSections`.
