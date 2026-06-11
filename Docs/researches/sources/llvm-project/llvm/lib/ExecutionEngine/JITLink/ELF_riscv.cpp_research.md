# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_riscv.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_riscv.cpp`
- Purpose: RISC-V ELF backend with GOT/PLT stub synthesis, fixup logic for many relocation forms, and an iterative relaxation pass for calls/alignment.
- Important symbols/config: `PerGraphGOTAndPLTStubsBuilder_ELF_riscv` synthesizes `$__GOT` and `$__STUBS`, rewrites `R_RISCV_GOT_HI20` and external-call edges, and emits fixed RV32/RV64 stub templates. `ELFJITLinker_riscv::applyFixup` implements opcode patching, HI20/LO12 pairing, ULEB128 pairing, and compressed-ISA relocations.
- Dependencies: `riscv.h`, `PerGraphGOTAndPLTStubsBuilder`, `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, generic ELF builder/linker utilities.
- Integration role: builder consumes RELA relocations, turning `R_RISCV_RELAX` into edge-kind mutation of the previous relocation. `link_ELF_riscv` adds EH-frame passes, mark-live, GOT/PLT stub building, and post-allocation relaxation.
- Risks: several fixups assume required relocation pairs exist (`R_RISCV_PCREL_HI20` for LO12, `R_RISCV_SET_ULEB128` for `SUB_ULEB128`); unsupported relaxations are silently ignored except calls; relaxation behavior depends on `+c`/`+zca` features in `SubtargetFeatures`.
- Study notes: the relaxation pipeline mirrors LoongArch structurally but is richer: it can shrink `auipc+jalr` calls to `jal` or compressed jumps and also rewrites alignment padding.
