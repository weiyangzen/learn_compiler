# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/FLATInstructions.td

Source group: `group-006448-b283d6213cd6`
Grouped report: `Docs/researches/groups/group-006448-b283d6213cd6_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/FLATInstructions.td`

- Purpose: this is the AMDGPU backend’s main TableGen spec for FLAT-family memory instructions: flat, global, scratch, LDS-transfer, prefetch, async LDS, tensor, and atomics. It defines both pseudo instructions used during selection/scheduling and the final per-generation encodings.
- Important symbols/config:
  - Address-selection `ComplexPattern`s at the top (`FlatOffset`, `GlobalOffset`, `ScratchOffset`, `GlobalSAddr*`, `ScratchSAddr`, `ScratchSVAddr`) are the selection hooks from DAG/GISel address forms into instruction operands.
  - `FLAT_Pseudo` is the semantic base class. It carries operand layout, memory effects, cache/control flags (`glc`, `dlc`, `sccb`, `cpol`-related support), address-mode capabilities (`has_saddr`, `has_vaddr`, `has_sve`), subtarget predicates, and counter behavior (`VM_CNT`, `LGKM_CNT`, `ASYNC_CNT`).
  - `FLAT_Real` and `VFLAT_Real` are the concrete encoders for 64-bit and 96-bit formats. `VFLAT_Real` is the newer wide encoding used by GFX12+.
  - Reusable multiclasses generate families of loads/stores/atomics: `FLAT_Flat_Load_Pseudo`, `FLAT_Global_Load_Pseudo`, `FLAT_Scratch_Load_Pseudo`, `FLAT_Atomic_Pseudo`, and their `_t16`, `_LDS`, `_AddTid`, `_Prefetch`, `_Tensor` variants.
  - `True16D16Table` and the final `GenericTable` definition create a helper table mapping true-16 instructions to their D16 hi/lo helpers.
- Dependencies/integration:
  - Built on target-wide TableGen infrastructure such as `InstSI`, `SIMCInstr`, `Enc64`, `Enc96`, `GCNPat`, named operands, register classes (`VGPROp_*`, `AVLdSt_*`, `SReg_*`), and many AMDGPU subtarget predicates (`HasFlatAddressSpace`, `HasFlatGlobalInsts`, `HasFlatScratchInsts`, `HasVmemPrefInsts`, `isGFX12Plus`, etc.).
  - The large “Patterns” section is the bridge from IR/legalized SelectionDAG nodes and AMDGPU intrinsics to these pseudo ops, including address-space-specific lowering and AddedComplexity tuning.
  - The per-generation sections (`CI`, `VI`, `GFX10`, `GFX11`, `GFX12`, `GFX1250`, `GFX13`) bind the abstract pseudos to exact opcodes, encoding families, assembler predicates, decoder namespaces, and mnemonic aliases.
- Risks:
  - This file duplicates the same logical ops across many generations and addressing modes; a change to one family can easily miss SADDR, RTN, AGPR, true16, LDS, or scratch variants.
  - Encoding details vary subtly by generation: `saddr` disabled encoding, `sve`/`lds` bit placement, `cpol` layout, segment bits, and 64-bit vs 96-bit encodings. These are easy regression points.
  - Pattern complexity ordering is doing real selection work. Small `AddedComplexity` or predicate mistakes could silently steer selection toward the wrong flat/global/scratch form.
  - GFX11+/GFX12+ introduce canonical mnemonic renames and aliases; assembler/disassembler compatibility depends on these staying consistent.
- Study notes:
  - Read in layers: `FLAT_Pseudo`/`FLAT_Real` first, then the load/store/atomic multiclasses, then the instantiated `defm`s, then the pattern classes, then generation-specific encodings.
  - The file models three distinct axes at once: semantic op family, address form (flat/global/scratch/SADDR/SVS/ST), and hardware generation. Keeping those axes separate helps navigation.
  - GFX12+ is the architectural pivot: `VFLAT_Real` moves these ops to the 96-bit VFLAT encoding and adds newer operations like block ops, conditional-sub atomics, invalidate/writeback, transpose loads, and async LDS traffic.
