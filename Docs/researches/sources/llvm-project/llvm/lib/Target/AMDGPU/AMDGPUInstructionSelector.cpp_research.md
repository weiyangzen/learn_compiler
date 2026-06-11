# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.cpp/chunk-a3c90cc33380-00001-of-00002_research.md` |
| 2 | 262144-266645 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.cpp/chunk-a3c90cc33380-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a3c90cc33380-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.cpp`

**Purpose:** Implements AMDGPU GlobalISel instruction selection, converting generic `G_*` MachineIR and AMDGPU generic pseudos/intrinsics into concrete AMDGPU machine opcodes. Much of the file is handwritten selection for cases TableGen cannot express cleanly: multi-output intrinsics, SCC/VCC moves, address-mode folding, M0 setup, image/DS/buffer/global LDS operations, VOP modifiers, and subtarget-specific opcode variants.

**Important symbols/configuration:** The selector is `AMDGPUInstructionSelector`, initialized with `GCNSubtarget`, `AMDGPURegisterBankInfo`, `SIInstrInfo`, `SIRegisterInfo`, and generated matcher code from `AMDGPUGenGlobalISel.inc`. `setupMF` caches `MRI`, `Subtarget`, and checks features. The central dispatcher is `select(MachineInstr &I)`, which first handles already-selected copies, then routes generic opcodes to helpers such as `selectCOPY`, `selectG_ADD_SUB`, `selectG_INTRINSIC`, `selectImageIntrinsic`, `selectG_TRUNC`, `selectG_BRCOND`, and many address-mode complex renderers.

**Dependencies:** This code depends heavily on LLVM CodeGen GlobalISel APIs (`MachineInstr`, `MachineIRBuilder`, `MachineRegisterInfo`, `InstructionSelector`, `GISelValueTracking`, `MIPatternMatch`) and AMDGPU target internals (`AMDGPUInstrInfo`, `SIRegisterInfo`, `AMDGPURegisterBankInfo`, `SIMachineFunctionInfo`, `AMDGPUBaseInfo`). It also consumes AMDGPU intrinsic IDs from `IntrinsicsAMDGPU.h`, target feature predicates from `GCNSubtarget`, and opcode/register-class definitions generated from TableGen.

**Selection behavior:** The file contains many manual lowers:
- Boolean and wave-mask handling via `isVCC`, `selectCOPY_SCC_VCC`, `selectCOPY_VCC_SCC`, `selectBallot`, and `selectG_BRCOND`.
- Integer arithmetic selection for scalar/vector add/sub, carry-producing add/sub, `MAD_64_32`, bitfield extract, `BITOP3`, and extension/truncation.
- Register composition/decomposition through `REG_SEQUENCE`, `COPY` with subregs, `G_MERGE_VALUES`, `G_UNMERGE_VALUES`, `G_EXTRACT`, `G_INSERT`, vector elt extraction/insertion, and 16-bit packing.
- Intrinsic-specific selection for WQM/WWM, writelane, div scale, compare intrinsics, SMFMAC, DS ordered/GWS/append/consume/BVH stack, buffer/global load-to-LDS, tensor LDS ops, named barriers, return address, group static size, reloc constants, and wave shuffle.
- Image intrinsic lowering chooses MIMG opcodes based on dimension, atomic/load/store flavor, D16, A16/G16, TFE/LWE, cache policy, NSA encoding, subtarget generation, and vdata/vaddr dword counts.

**Addressing role:** A large portion provides complex operand renderers for TableGen patterns: SMRD offsets, flat/global/scratch offsets, global `saddr + voffset`, scratch SV addressing, MUBUF addr64/offset/scratch modes, DS offsets/read2 offsets, buffer SMRD immediates, and scaled offsets. These helpers inspect `G_PTR_ADD`, constants, register banks, known bits, inbounds flags, and target offset legality to decide whether immediates or SGPR/VGPR operands can be folded.

**Risks and sharp edges:** Many paths assume earlier legalization/regbank selection shaped the MIR correctly; failures usually return `false` or rely on assertions. SCC/VCC and `s1` are especially delicate because AMDGPU represents booleans differently across SALU/VALU and wave32/wave64. M0 insertion is frequent and ordering-sensitive. Address folding has correctness constraints around signedness, inbounds flat offsets, scratch swizzle bugs, DS offset legality, and cache-policy virtual bits. Several comments call out TableGen limitations, TODOs, and workarounds; changes here can silently affect generated assembly legality.

**Study notes:** Read this file alongside the selector header and AMDGPU TableGen patterns, because many helpers are complex renderers invoked from generated matching code rather than only from `select()`. Trace by opcode family: start with `select()`, then inspect the helper it calls, then note where it falls back to `selectImpl`. For ABI/binary-tooling relevance, focus on emitted physical registers (`SCC`, `VCC`, `EXEC`, `M0`), memory operand cloning/reconstruction, resource descriptor construction, cache policy bits, subregister indices, and subtarget opcode selection. The provided chunk ends mid-function at `renderExtractSWZ`, so behavior after that point is not visible here.

### Chunk 2: `chunk-a3c90cc33380-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructionSelector.cpp`

This chunk contains renderer/helper methods used by `AMDGPUInstructionSelector` to translate matched generic/selection operands into AMDGPU machine-instruction operands, mostly immediates encoding cache policy, modifiers, rounding modes, frame indices, and inline-immediate legality.

Important symbols and behavior:

- `renderExtractCpolSetGLC` masks an input cache-policy immediate using GFX12-aware `AMDGPU::CPol::ALL` vs `ALL_pregfx12`, then forcibly sets `AMDGPU::CPol::GLC`.
- The preceding visible swizzle renderer similarly extracts `CPol::SWZ` or `SWZ_pregfx12` depending on `AMDGPU::isGFX12Plus(STI)`.
- `renderFrameIndex` emits a frame index from `MI.getOperand(1)`, ignoring the passed `OpIdx`.
- `renderFPPow2ToExponent` reads an FP immediate from operand 1, computes `APFloat::getExactLog2Abs()`, asserts the value is exact, and emits the exponent.
- `renderRoundMode` remaps LLVM/GISel rounding-mode enum values into AMDGPU `FP_ROUND_*` encoding with `(imm + 3) % 4`.
- `renderVOP3PModsNeg`, `renderVOP3PModsNegs`, and `renderVOP3PModsNegAbs` build `SISrcMods` bitmasks, always starting from `OP_SEL_1`, then conditionally adding/toggling `NEG`, `NEG_HI`, and `ABS`.
- `renderPrefetchLoc` converts a cache-policy scope-like immediate from operand 2 into encoded `CPol::SCOPE_*` bits and clamps CU prefetch scope upward to `SCOPE_SE` when `Subtarget->hasSafeCUPrefetch()` is false.
- `renderScaledMAIIntrinsicOperand` maps a 2-bit immediate into `SISrcMods::OP_SEL_0` and `OP_SEL_1`.
- `isInlineImmediate(APInt)` and `isInlineImmediate(APFloat)` delegate inline-constant legality to `TII.isInlineConstant`.

Visible dependencies include `MachineInstr`, `MachineInstrBuilder`, `APInt`, `APFloat`, `AMDGPU::CPol`, `AMDGPU::isGFX12Plus`, `SISrcMods`, `STI`, `Subtarget`, and `TII`. These helpers are tightly integrated with instruction-selection pattern rendering: they are small adapter functions that encode target-specific operand formats after a match has selected an AMDGPU instruction form.

Risks and edge cases:

- Several renderers hard-code operand indices `1` or `2` instead of using `OpIdx`; this is intentional only if the generated matcher always calls them with the expected instruction shape.
- `renderFPPow2ToExponent` relies on an assertion for exact powers of two; non-assert builds would still emit `INT_MIN` if called incorrectly.
- Cache-policy masking is architecture-version-sensitive, so incorrect `STI` or pre-GFX12/GFX12 bit definitions would silently encode wrong policy bits.
- `renderPrefetchLoc` depends on `SCOPE_MASK`, `SCOPE_SHIFT`, and the safety rule for CU prefetch; this is ABI/hardware-behavior sensitive.
- The `SISrcMods` functions use XOR from a default `OP_SEL_1` value. This works only if the intended operation is toggling bits from that baseline, not unconditional OR in all cases.

Study notes: this chunk is useful for understanding how AMDGPU GlobalISel lowers abstract operands into compact target encodings. Pay particular attention to operand-number assumptions, GFX12 policy differences, and the distinction between semantic enum values and final encoded immediate fields.
