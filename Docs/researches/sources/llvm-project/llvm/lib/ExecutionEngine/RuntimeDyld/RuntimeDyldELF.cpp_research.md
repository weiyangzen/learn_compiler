# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldELF.cpp

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldELF.cpp`
Purpose: implements ELF-specific loading, debug-object reconstruction, relocation parsing/application, GOT/stub/IFunc handling, ABI quirks, and EH-frame registration for RuntimeDyld.

Important symbols/configuration:
- `DyldELFObject` is a mutable ELF wrapper used to synthesize debug objects whose section/symbol addresses match loaded addresses.
- `LoadedELFObjectInfo::getObjectForDebug` returns a copied-and-patched ELF object for DWARF consumers.
- `RuntimeDyldELF` tracks ELF-specific state: GOT section/allocation (`GOTSectionID`, `CurrentGOTIndex`, `GOTOffsetMap`), pending relocations, unregistered `.eh_frame` sections, MIPS ABI flags, and IFunc stub state.
- Large set of relocation resolvers by architecture: x86/x86_64, AArch64, ARM, LoongArch64, PPC32/64, SystemZ, BPF, RISCV, MIPS.
- `processRelocationRef` is the ELF relocation dispatcher; it decides when to:
  - emit simple relocations
  - materialize stubs for branch range/external calls
  - allocate GOT entries
  - rewrite/optimize TLS sequences on x86_64
  - pair pending MIPS/RISCV relocations
  - special-case PPC64 TOC/OPD semantics
- `finalizeLoad` allocates deferred sections like IFunc stubs and `.got`, records `.eh_frame`, checks unresolved MIPS HI/LO pairing, then resets transient GOT state.
- `createIFuncResolver` / `createIFuncStub` currently only support x86_64.

Dependencies/integration:
- Extends the common machinery in `RuntimeDyldImpl`.
- Depends on `ELFObjectFileBase`, `ELF` constants, endian helpers, and target triples.
- Interacts with `RTDyldMemoryManager` for code/data/TLS allocations and EH-frame registration.
- Supplies debug objects consumed by `PerfJITEventListener` and potentially other DWARF users.

Risks:
- Extremely architecture- and ABI-sensitive; many paths use `report_fatal_error` or `llvm_unreachable` for unsupported relocation cases.
- Some optimizations patch instruction bytes in place based on exact code-sequence matching, especially x86_64 TLS transforms.
- GOT/IFunc sections are created lazily and depend on correct deferred-finalization ordering.
- MIPS and RISCV pending-relocation matching is stateful; mismatches surface late in `finalizeLoad` or at resolution time.
- Branch-stub decisions sometimes depend on conservative assumptions before final load addresses are known.

Study notes:
- This is the densest implementation file in the subset and the backend-specific heart of RuntimeDyld.
- A productive reading strategy is:
  1. `loadObject` / `processRelocationRef`
  2. GOT/stub helpers
  3. per-arch `resolve*Relocation`
  4. `finalizeLoad`
- The file also shows the old MCJIT linker’s breadth of target support and why newer linkers aim to replace this complexity.
