# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp/chunk-286716b4bba5-00001-of-00002_research.md` |
| 2 | 262144-317698 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp/chunk-286716b4bba5-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-286716b4bba5-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp` (chunk 1/2)

- **Purpose:** Implements AMDGPU’s `LegalizerInfo` for LLVM GlobalISel. This chunk does two main jobs: it declares legality predicates/mutations for AMDGPU register and memory forms, then defines a large set of custom legalization routines that rewrite generic MIR ops into AMDGPU-compatible forms.

- **Important symbols/configuration:**
  - `EnableNewLegality`: hidden `cl::opt<bool>` gating older selection-pattern-compatible legality vs newer desired legality.
  - `MaxRegisterSize = 1024`: central ceiling for scalar/vector register legalization.
  - Helper predicates/mutations such as `isSmallOddVector`, `moreEltsToNext32Bit`, `bitcastToRegisterType`, `isRegisterType`, `isRegisterClassType`, `isLoadStoreLegal`, `shouldWidenLoad`.
  - Large canonical `LLT` constants (`S32`, `V2S16`, `V4S32`, etc.) and legal type lists (`AllScalarTypes`, `AllS32Vectors`, `AllVectors`).
  - `AMDGPULegalizerInfo::AMDGPULegalizerInfo(...)`: the core rule table builder using `getActionDefinitionsBuilder(...)`.
  - `legalizeCustom(...)`: dispatch table for hand-written legalization.
  - Notable custom helpers in this chunk: buffer resource casting (`castBufferRsrc*`), addrspace casts, global value lowering, load/store rewriting, FP math legalization, div/rem lowering, wide multiply expansion, preloaded-argument loading, buffer/image intrinsic rewriting.

- **Dependencies visible here:**
  - AMDGPU target internals: `GCNSubtarget`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `SITargetLowering`, AMDGPU address-space constants, AMDGPU intrinsics/opcodes.
  - GlobalISel infrastructure: `LegalizerHelper`, `MachineIRBuilder`, `MachineRegisterInfo`, `LegalityQuery`, `LegalizeActions`, `LegalizeMutations`.
  - Memory/instruction metadata: `MachineMemOperand`, pointer info, atomic ordering, fast-math flags.
  - This file is tightly coupled to subtarget feature probes like `has16BitInsts`, `hasVOP3PInsts`, `hasMad64_32`, `hasFlatAddressSpace`, `hasFractBug`, `hasFastFMAF32`, `hasClusters`.

- **Integration role:**
  - Sits between generic MIR generation and AMDGPU instruction selection/regbanking.
  - Encodes which generic ops are legal as-is, which should be widened/narrowed/scalarized/bitcast/lowered, and which need target-specific custom expansion.
  - Bridges generic pointer/address-space semantics into AMDGPU-specific encodings, especially flat/local/private/constant/buffer-resource handling.
  - Handles ABI-sensitive inputs such as kernarg pointers, workgroup/workitem IDs, implicit arguments, queue/aperture registers, LDS globals, and buffer/image operand packing.

- **Notable behavior in this chunk:**
  - Load/store legality is highly address-space- and alignment-dependent, with explicit handling for extending/truncating accesses, odd-width accesses, 96-bit ops, and buffer-resource pointer hacks.
  - Buffer resource pointers in address space 8 are deliberately rewritten between pointer-ish forms and `v4i32`/`s128`-like forms because selector/regclass support is incomplete.
  - Many FP ops are custom-lowered with denormal handling and subtarget-specific approximations: `fdiv`, `fsqrt`, `flog*`, `fexp*`, `fpow`, `ffloor`, `froundeven`, `ffrexp`.
  - Integer `div/rem` and wide `mul` are expanded into AMDGPU-friendly multi-instruction sequences rather than relying on generic lowering.
  - `G_ADDRSPACE_CAST` is especially target-specific, with explicit flat/local/private aperture logic and globally addressable scratch handling.

- **Risks / maintenance hotspots:**
  - Very feature-flag-driven: behavior changes materially with subtarget capabilities, so regressions can be architecture-specific.
  - Several comments call out hacks/workarounds, especially around SelectionDAG compatibility, buffer resources, load/store bitcasts, and image/register layouts.
  - FP custom lowering is sensitive to denorm mode, IEEE mode, and fast-math flags; mistakes here can become silent numerical miscompiles.
  - Custom memory legalization rewrites MMOs/types/alignments directly; subtle bugs here can affect correctness, aliasing, or codegen legality.
  - `legalizeCustom` is a large manual dispatch surface; adding new generic op support requires keeping rule-table legality and custom code in sync.

- **Study notes:**
  - Read this file in two passes: first the constructor rule table, then the custom legalization bodies for the ops marked `.custom()`/`.customFor()`.
  - Track three recurring themes: register-class legality, address-space semantics, and denorm/fast-math behavior.
  - When debugging a legalization issue, start from the generic opcode’s builder entry in the constructor, then jump to the corresponding `legalize*` function if marked custom.
  - For memory issues, focus on `isLoadStoreSizeLegal`, `shouldBitcastLoadStoreType`, `legalizeLoad`, `legalizeStore`, and buffer/image helper paths.
  - This is only chunk 1/2, so image-intrinsic handling and any remaining custom logic past the visible cutoff are incomplete from this view.

### Chunk 2: `chunk-286716b4bba5-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULegalizerInfo.cpp`

This chunk is AMDGPU GlobalISel legalization logic for target-specific intrinsics and pseudo-instructions. It rewrites generic AMDGPU intrinsics into AMDGPU-specific generic machine opcodes, fixes operand layouts, adds memory operands, handles subtarget feature gates, and inserts legalization glue such as packing, truncation, bitcasts, unmerges, and control-flow pseudos.

Important symbols and behavior:

- Image intrinsic legalization, shown from the middle of a larger function, handles D16/A16/G16 image forms, TFE returns, atomics, stores, gather/load dmask behavior, NSA/partial-NSA address layout, packed 16-bit operands, and result repacking.
- Subtarget feature checks drive legality and encoding choices:
  - `ST.hasG16()`, `ST.hasA16()`
  - `ST.hasNSAEncoding()`, `ST.hasPartialNSAEncoding()`
  - `ST.getNSAMaxSize(...)`, `ST.getNSAThreshold(MF)`
  - `ST.hasUnpackedD16VMem()`
- Image legalization rewrites opcodes to:
  - `G_AMDGPU_INTRIN_IMAGE_LOAD`
  - `G_AMDGPU_INTRIN_IMAGE_LOAD_D16`
  - `G_AMDGPU_INTRIN_IMAGE_LOAD_NORET`
  - `G_AMDGPU_INTRIN_IMAGE_STORE`
  - `G_AMDGPU_INTRIN_IMAGE_STORE_D16`
- `legalizeSBufferLoad` lowers `amdgcn_s_buffer_load` to scalar buffer load pseudos, including subword scalar loads when supported. It also synthesizes a `MachineMemOperand`, handles buffer resource casting, bitcasts unusual load/store types, and widens non-power-of-two result sizes.
- `legalizeSBufferPrefetch` replaces the intrinsic with `G_AMDGPU_S_BUFFER_PREFETCH` and casts the resource argument to `v4i32`.
- Trap handling is split across:
  - `legalizeTrap`
  - `legalizeTrapEndpgm`
  - `legalizeTrapHsaQueuePtr`
  - `legalizeTrapHsa`
  - `legalizeDebugTrap`
- Trap legalization chooses between `S_ENDPGM`, `S_TRAP`, simulated traps, and queue-pointer setup depending on trap ABI, code object version, and subtarget features.
- BVH ray intersection intrinsics are lowered by:
  - `legalizeBVHIntersectRayIntrinsic`
  - `legalizeBVHDualOrBVH8IntersectRayIntrinsic`
- BVH legalization computes concrete MIMG opcodes with `AMDGPU::getMIMGOpcode`, packs ray data differently for GFX10/GFX11/GFX12, A16/non-A16, NSA/non-NSA, and 32-bit/64-bit node pointers.
- `legalizeStackSave` lowers stack save to `G_AMDGPU_WAVE_ADDRESS`.
- `legalizeWaveID` extracts wave ID from `TTMP8[29:25]` using `buildUbfx`, gated by architected SGPR support.
- `legalizeConstHwRegRead` emits `S_GETREG_B32_const` with encoded hardware-register fields.
- `legalizeGetFPEnv` / `legalizeSetFPEnv` read and write mode/trap floating-point environment state using `amdgcn_s_getreg` / `amdgcn_s_setreg`.

The central dispatcher is `legalizeIntrinsic`. It switches on LLVM intrinsic IDs and routes to specialized helpers for AMDGPU control flow, preloaded kernel arguments, workgroup/workitem IDs, buffer operations, atomics, lane operations, BVH operations, traps, cooperative atomics, AV loads/stores, load monitors, and image intrinsics.

Dependencies visible in the chunk include LLVM GlobalISel classes such as `LegalizerHelper`, `MachineIRBuilder`, `MachineRegisterInfo`, `MachineInstr`, `MachineMemOperand`, `LLT`, `Register`, and AMDGPU-specific target interfaces such as `GCNSubtarget`, `SIMachineFunctionInfo`, `SITargetLowering`, `SIRegisterInfo`, `AMDGPUFunctionArgInfo`, `AMDGPU::ImageDimIntrinsicInfo`, and AMDGPU opcode/enumeration namespaces.

Integration role:

- This file is a target legalization bridge between IR-translated generic intrinsics and later AMDGPU instruction selection.
- It normalizes operand types and layouts so selector patterns and AMDGPU pseudo opcodes can consume them.
- It also enforces hardware feature constraints early, returning `false` or diagnosing unsupported intrinsics where the subtarget cannot encode the requested operation.
- Several paths preserve or synthesize memory metadata with `cloneMemRefs`, `addMemOperand`, or IRTranslator-provided mem operands.

Risks and sharp edges:

- Many operand indexes are hard-coded, so intrinsic signature changes can silently break legalization.
- Several paths depend on exact LLT shapes, especially D16 image returns, TFE results, BVH packed lanes, and SWMMAC index operands.
- Image legalization contains many interacting feature gates: A16/G16, packed atomics, D16, TFE, NSA, partial NSA, and unpacked D16 VMEM.
- Some TODO/FIXME comments indicate known fragility:
  - intrinsic memory operands are synthesized because definitions are not ideal;
  - tablegen match combiners cannot yet match some intrinsic patterns;
  - image D16/TFE repacking could be improved;
  - atomic vector support is intentionally limited.
- Unsupported subtargets are sometimes diagnosed and return `false`; other cases simply return `false`, relying on surrounding legalization failure handling.

Study notes:

- Read this chunk as legalization, not final instruction selection. Many emitted opcodes are AMDGPU generic pseudos.
- Track `MI` mutations carefully: common operations are `setDesc`, `removeOperand`, operand register replacement, adding immediates, cloning mem refs, and erasing the original intrinsic.
- For image operations, first understand `DMask`, `IsA16`, `IsG16`, `IsD16`, `IsTFE`, and `UseNSA`; most control flow follows from those flags.
- For trap legalization, note the ABI split: non-HSA or disabled trap handler uses `S_ENDPGM`; HSA paths use `S_TRAP`, sometimes with queue pointer setup.
- For BVH intrinsics, the key is operand packing: the same semantic inputs are rearranged into hardware-specific MIMG operand layouts.
