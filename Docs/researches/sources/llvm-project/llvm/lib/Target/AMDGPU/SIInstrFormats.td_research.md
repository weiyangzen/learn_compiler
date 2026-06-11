# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrFormats.td

Source group: `group-006456-ae35b0ac8c39`
Grouped report: `Docs/researches/groups/group-006456-ae35b0ac8c39_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrFormats.td`
TableGen source defining AMDGPU SI-era instruction format metadata, encoding containers, and shared instruction-class bitfields. This file is foundational ABI/tooling input because it determines opcode flags, encoding layouts, and generated predicates used throughout machine codegen passes.

Important symbols and configuration:
- `class InstSI` extends `AMDGPUInst` and declares a large set of per-instruction format/behavior bits: SALU/VALU families, memory formats (`MUBUF`, `MIMG`, `FLAT`, `DS`, etc.), wait-counter relevance (`VM_CNT`, `EXP_CNT`, `LGKM_CNT`, `TENSOR_CNT`, `ASYNC_CNT`), atomic traits, clamp flags, flat segment bits, uniformity flags, and more.
- These bits are packed into `TSFlags{0..63}` and explicitly documented as needing to stay in sync with the C++ `SIInstrFlags` enum. Multiple passes in this subset rely on those flags.
- Default instruction properties are also set here: `SchedRW = [Write32Bit]`, default asm variant, and `hasExtraSrcRegAllocReq` for constant-bus-aware register allocation constraints.
- Pseudo-instruction bases are defined via `PseudoInstSI`, `SPseudoInstSI`, `VPseudoInstSI`, `CFPseudoInstSI`.
- Encoding container classes `Enc32`, `Enc64`, `Enc96`, `Enc128` provide fixed-width `Inst` fields and `Size`.
- Concrete encoding skeletons include `VINTRPe`, pre-GFX11 and GFX10/GFX11 MIMG encodings, `VSAMPLEe`, `VIMAGEe`, `EXPe`, and export encoding variants (`EXPe_ComprVM`, `EXPe_Row`).
- `VINTRPCommon` marks interpolation instructions as VALU-like but `readnone`/side-effect-free despite reading parameter values from special LDS-backed storage.

Dependencies and integration role:
- Feeds TableGen-generated opcode/operand/decoder/encoder metadata used by instruction selection, assembly/disassembly, scheduling, hazard passes, and waitcnt logic.
- `SIInsertWaitcnts.cpp` and `SIInsertHardClauses.cpp` both depend indirectly on these TSFlags through `SIInstrInfo` predicates and opcode properties such as `maybeAtomic`, `ScalarStore`, `ASYNC_CNT`, `FlatGlobal`, `FlatScratch`, `IsAtomicRet`, `GWS`, and format-family bits.
- Encoding classes define binary layout relevant to assembler/disassembler and backend emission.

Risks:
- TSFlag bit positions are manual and brittle; any drift from the corresponding C++ enum would silently corrupt target predicates.
- Many later passes assume semantic correctness of flags like `VM_CNT`, `LGKM_CNT`, `ScalarStore`, `TiedSourceNotRead`, `IsAtomicNoRet`, and segment bits.
- Encoding classes hardcode bit placements for multiple generations; mistakes here affect binary compatibility directly.

Study notes:
- Treat `InstSI` as the semantic schema for AMDGPU machine instructions.
- The TSFlags block is especially important because it is the metadata bridge between TableGen and C++ passes.
- The encoding classes are partial layouts, not full instruction definitions; they become useful when read alongside actual opcode definitions that instantiate them.
