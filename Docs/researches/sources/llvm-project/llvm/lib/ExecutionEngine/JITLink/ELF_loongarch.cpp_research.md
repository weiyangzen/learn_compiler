# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_loongarch.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_loongarch.cpp`
- Purpose: LoongArch ELF backend plus a substantial in-file relaxation engine for alignment and relocation shrinking/rewriting.
- Important symbols/config: `ELFJITLinker_loongarch::applyFixup` contains the architecture’s fixup semantics directly, including branches, page relocs, paired `PCAddHi20`/`PCAddLo12`, calls, arithmetic add/sub relocations, and ULEB128 patching. `relax()` runs iterative block/symbol/edge rewriting after allocation.
- Dependencies: `loongarch.h`, `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, generic GOT/PLT builders, generic ELF builder.
- Integration role: builder maps RELA relocations to `loongarch::EdgeKind_loongarch`, handles special `R_LARCH_MARK_LA` ignore and `R_LARCH_RELAX` modifier behavior, and the linker installs EH-frame passes, GOT/PLT build, and post-allocation relaxation.
- Risks: `getRelaxableRelocationKind` is mostly a stub (“ignore all relaxations now”), so only explicit `AlignRelaxable` flow is meaningfully handled; `R_LARCH_RELAX` assumes the immediately preceding edge is the relaxable one; paired `PCAddLo12` lookup depends on post-allocation `gatherLoongArchPCAddHi20`.
- Study notes: relaxation updates symbol offsets/sizes as bytes are removed, then rewrites block contents and edge offsets. This is one of the more stateful backends and worth reading alongside RISC-V for pattern comparison.
