# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldELF.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldELF.h`
- Purpose: ELF-specific `RuntimeDyldImpl` subclass for MC-JIT runtime linking. It declares the ELF relocation pipeline, GOT/stub management, TLS handling, EH-frame registration, and architecture dispatch.
- Important symbols/configuration: `resolveRelocation(...)` overloads per target (`x86`, `x86_64`, `AArch64`, `ARM`, `LoongArch64`, `PPC32/64`, `SystemZ`, `BPF`, `RISCV`); `getMaxStubSize()` and `getStubAlignment()` encode ABI-specific stub requirements; MIPS ABI state is controlled via `setMipsABI`.
- Dependencies: built on `RuntimeDyldImpl`, LLVM object abstractions, `DenseMap`, `StringMap`, `SmallVector`, and `Triple::ArchType`. GOT-related helpers depend on `RelocationValueRef`, `RelocationEntry`, section IDs, and target-specific relocation kinds.
- Integration role: this is the central ELF loader contract used by concrete target logic, including GOT slot allocation, delayed relocations (`PendingRelocs`), IFUNC stub generation, and EH-frame bookkeeping (`UnregisteredEHFrameSections`).
- Risks: many behaviors are arch-conditional and stateful (`GOTSectionID`, `CurrentGOTIndex`, `SectionToGOTMap`, `IFuncStubSectionID`), so correctness depends on matching relocation semantics, stub sizing, and symbol-offset tracking exactly. MIPS and TLS paths are especially easy to break because they use deferred or synthetic relocations.
- Study notes: follow the data flow from `processRelocationRef` -> relocation classification -> GOT/stub allocation -> final `resolveRelocation`; pay attention to `RelocationValueRef` as the deduplication key for GOT/stub entries.
