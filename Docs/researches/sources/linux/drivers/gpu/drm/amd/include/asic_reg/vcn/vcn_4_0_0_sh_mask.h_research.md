# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_780465b578cc_0001: lines 1-2276
- chunk_b2a1e721a73f_0002: lines 2277-4742
- chunk_d51cc1c02da0_0003: lines 4743-7295
- chunk_bc63a7d99381_0004: lines 7296-8937

## Synthesized Findings

### chunk_780465b578cc_0001 lines 1-2276

# Chunk Research: chunk_780465b578cc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`
Line range: 1-2276

## Scope

This chunk is the opening slice of the generated AMD VCN 4.0.0 shift/mask header for the `uvd0_uvddec` address block. It contains the AMD MIT-style license, opens the `_vcn_4_0_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor API. It has no functions, structs, enums, inline helpers, or executable statements. It covers early VCN/UVD clock-gating and scalable-UVD clock-gating registers: `UVD_TOP_CTRL`, top-level `UVD_CGC_GATE` and `UVD_CGC_CTRL`, repeated `*_SUVD_CGC_GATE` groups, repeated `*_SUVD_CGC_GATE2` groups, and the start of repeated `*_SUVD_CGC_CTRL` groups. The chunk ends at line 2276 inside `SCM_SUVD_CGC_CTRL`, after only the first `SRE_MODE__SHIFT` macro of that register group.

## APIs And Data Defined

- Public API surface consists of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible range has 2,200 `#define` lines: 1 include-guard macro, 1,100 shift macros, and 1,099 mask macros. The shift/mask count is intentionally imbalanced because the requested chunk ends before the `SCM_SUVD_CGC_CTRL__SRE_MODE_MASK` and the rest of that group.
- `UVD_TOP_CTRL` exposes `STANDARD` and `STD_VERSION` fields.
- `UVD_CGC_GATE` exposes gate bits for major UVD blocks: `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_MC`, `LMI_UMC`, `IDCT`, `MPRD`, `MPC`, `LBSI`, `LRBBM`, UDEC subblocks, `WCB`, `VCPU`, `MMSCH`, `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, and `PPU`.
- `UVD_CGC_CTRL` exposes global/dynamic clock-gating controls: `DYN_CLOCK_MODE`, `CLK_GATE_DLY_TIMER`, `CLK_OFF_DELAY`, and per-block `*_MODE` bits for the same UVD clock domains.
- Full-width `*_SUVD_CGC_GATE` groups repeat a 32-bit gate layout for many SUVD blocks, including `AVM`, `CDEFE`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. Their fields span common codec/pipeline domains such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264/HEVC/VP9/AV1 variants, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `FBC_PCLK`, `FBC_CCLK`, `SCM_AV1`, and `SMPA`.
- `*_SUVD_CGC_GATE2` groups extend the gate map for newer/extra domains: `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, optional `AVM_0`/`AVM_1`, and optional `SIT_NXT_CMN`/`SIT_NXT_DEC`/`SIT_NXT_ENC`. `UVD_MPBE0_SUVD_CGC_GATE2` and `UVD_MPBE1_SUVD_CGC_GATE2` are shorter seven-field forms.
- Visible `*_SUVD_CGC_CTRL` groups start at `AVM_SUVD_CGC_CTRL` and include full groups through `SAOE_SUVD_CGC_CTRL`, then begin `SCM_SUVD_CGC_CTRL`. These map `*_MODE` bits for SUVD clock-gating mode selection, including codec, MPBE, AV1, AVM, SIT_NXT, FBC clock, and `CDEFE_MODE` domains.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through code that reads, masks, shifts, and writes VCN MMIO registers.

The consuming flow is typically:

1. A VCN 4.0 implementation includes `vcn_4_0_0_offset.h` for register addresses and `vcn_4_0_0_sh_mask.h` for fields.
2. Driver code reads a register through `RREG32_SOC15(...)` or related DPG/indirect helpers.
3. It clears or sets bitfields using these `*_MASK` macros and composes small values with `value << *_SHIFT`.
4. It writes the result back with `WREG32_SOC15(...)`, `WREG32_SOC15_DPG_MODE(...)`, or similar register helpers.

Visible downstream uses in `vcn_v4_0.c` and related VCN 4.0 variants use these macros to enable, disable, or switch hardware/software clock-gating mode for UVD and SUVD domains. For example, top-level `UVD_CGC_CTRL` delay fields are programmed with shift macros, while `UVD_CGC_GATE`, `UVD_SUVD_CGC_GATE`, and `UVD_SUVD_CGC_CTRL` masks are ORed or cleared as groups.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- The constants define the bit layout of VCN clock-gating registers. Consuming code mutates hardware state by applying these constants to MMIO registers.
- `*_GATE` fields represent clock-gate enable/disable state for named UVD/SUVD hardware subblocks and codec-specific pipelines.
- `*_CTRL` fields represent clock-gating mode selection and timing state, including dynamic clock mode and gate/off delay timers.
- The repeated register-family layouts encode an important hardware invariant: many SUVD blocks share identical bit positions, allowing driver code to apply the same field names to different register prefixes.
- The `L` suffix on masks makes them C long integer constants. Consumers generally assign them to 32-bit register temporaries, so the values must remain within the intended 32-bit hardware register layout.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_offset.h`, which supplies the `reg...` register address macros. The shift/mask constants are not useful for MMIO access without the matching offsets.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.c` include this header directly.
- VCN 4.0 variant files such as `vcn_v4_0_3.c` and `vcn_v4_0_5.c` use the same macro names for closely related register programming flows.
- Register access depends on AMDGPU SOC15 register helpers (`RREG32_SOC15`, `WREG32_SOC15`, DPG-mode write helpers, and indirect write helpers) and on the generated VCN base/register address definitions.
- Semantic correctness depends on the external ASIC register database or generator that produced this header. This file is a generated hardware contract, not a source of independently validated behavior.

## Risks And Invariants

- Exact bit positions are the primary invariant. Changing any shift or mask can silently program the wrong hardware field and break VCN clock-gating, power behavior, codec blocks, or firmware interaction.
- Macro names are part of the API. Driver code token-references names like `UVD_SUVD_CGC_CTRL__SRE_MODE_MASK`; renaming a field or prefix breaks compilation even if the numeric value stays unchanged.
- The repeated gate layouts are easy to mis-edit. A field copied from one `*_SUVD_CGC_GATE` prefix to another usually looks valid but may target a different hardware register.
- `*_GATE2` groups are not all the same width. Most include AVM and SIT_NXT fields, while MPBE-specific forms in this chunk stop at `CDEFE`; validators must not assume a uniform 12-field layout for every `GATE2` prefix.
- `*_CTRL` groups reserve gaps: visible fields use bits 0-22, then `FBC_PCLK`/`FBC_CCLK` at 28-29 and `CDEFE_MODE` at 30. Automated compaction or sequential-field assumptions would be wrong.
- The requested line range is not a complete standalone header. The include guard closes much later in the 8,937-line file, and line 2276 cuts off inside `SCM_SUVD_CGC_CTRL`.
- Because the file is generated, manual edits are likely to be overwritten by register-header regeneration and should be treated as changes to generated output.

## Unresolved Cross-Chunk References

- The rest of `SCM_SUVD_CGC_CTRL` starts after line 2276, including the remaining shifts and all masks for that group.
- Later chunks contain the rest of the SUVD CGC control groups, additional VCN/UVD register field definitions, JPEG-related clock-gating fields, memory-interface fields, ring-buffer fields, power/status fields, and the closing include guard.
- Absolute register addresses are outside this chunk in `vcn_4_0_0_offset.h` and SOC15 base address tables.
- The actual runtime policies that choose which masks to set or clear are outside this chunk, mostly in VCN/JPEG/UMSCH implementation files.
- Hardware-level meaning of each codec-domain abbreviation (`SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SITE`, `CDEFE`, `MPBE`, and others) is not defined in this header; it must be inferred from AMD IP documentation, generated register specs, or consuming driver code.


### chunk_b2a1e721a73f_0002 lines 2277-4742

# Chunk Research: chunk_b2a1e721a73f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`  
Line range: 2277-4742

## Scope And Role

This chunk is part of the generated AMD VCN 4.0.0 register field header. It exports C preprocessor constants for register bit shifts and masks, not executable code. The visible contract is a large set of `#define` names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers include AMDGPU/VCN driver code that constructs, decodes, or tests MMIO register values using the companion register-offset headers. The chunk does not define register addresses; it defines field layout within registers.

The chunk begins in the middle of `SCM_SUVD_CGC_CTRL` and ends in the middle of `UVD_LMI_SPH`, so both boundaries require cross-chunk context for complete per-register coverage.

## API Surface

The public API is the macro namespace for VCN/UVD register fields. Major groups visible in this chunk include:

- Sub-UVD clock-gating control macros: `SCM_SUVD_CGC_CTRL`, `SDB_SUVD_CGC_CTRL`, `SIT0_NXT_SUVD_CGC_CTRL`, `SIT1_NXT_SUVD_CGC_CTRL`, `SIT2_NXT_SUVD_CGC_CTRL`, `SIT_SUVD_CGC_CTRL`, `SMPA_SUVD_CGC_CTRL`, `SMP_SUVD_CGC_CTRL`, `SRE_SUVD_CGC_CTRL`, `UVD_MPBE0_SUVD_CGC_CTRL`, `UVD_MPBE1_SUVD_CGC_CTRL`, and `UVD_SUVD_CGC_CTRL`.
- VCN/UVD global clock, reset, and status fields: `UVD_CGC_CTRL3`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_STATUS2`, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, and `UVD_WIG_CTRL`.
- Host/firmware command and mailbox fields: `UVD_GPCOM_VCPU_DATA0`, `UVD_GPCOM_VCPU_DATA1`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0`, `UVD_GPCOM_SYS_DATA1`, `UVD_GPCOM_VCPU_CMD`, `UVD_DRV_FW_MSG`, and `UVD_FW_DRV_MSG_ACK`.
- Interrupt enable/status/ack/route fields: `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_STATUS`, `UVD_VCPU_INT_ACK`, `UVD_VCPU_INT_ROUTE`, `UVD_SUVD_INT_EN`, `UVD_SUVD_INT_STATUS`, `UVD_SUVD_INT_ACK`, `UVD_ENC_VCPU_INT_EN`, `UVD_ENC_VCPU_INT_STATUS`, `UVD_ENC_VCPU_INT_ACK`, `UVD_MASTINT_EN`, `UVD_SYS_INT_EN`, `UVD_SYS_INT_STATUS`, `UVD_SYS_INT_ACK`, plus secondary variants `UVD_VCPU_INT_STATUS2`, `UVD_VCPU_INT_ACK2`, `UVD_VCPU_INT_EN2`, `UVD_SUVD_INT_STATUS2`, `UVD_SUVD_INT_EN2`, and `UVD_SUVD_INT_ACK2`.
- Ring-buffer, context, and decode-control fields: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, numbered `UVD_RB_*2..4`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RB_ARB_CTRL`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CXW_*`, `UVD_JOB_DONE`, `UVD_JOB_START`, `UVD_NO_OP`, `UVD_CBUF_ID`, MPEG2/picture controls, and scratch registers `UVD_GP_SCRATCH0..23`.
- VCPU cache/control fields under address block comment `uvd0_ecpudec`: `UVD_VCPU_CACHE_OFFSET0..8`, `UVD_VCPU_CACHE_SIZE0..8`, `UVD_VCPU_NONCACHE_OFFSET0..1`, `UVD_VCPU_NONCACHE_SIZE0..1`, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE`, `UVD_VCPU_TRCE_RD`, `UVD_VCPU_IND_INDEX`, and `UVD_VCPU_IND_DATA`.
- MPC decoder fields under `uvd0_uvd_mpcdec`: `UVD_MP_SWAP_CNTL`, `UVD_MP_SWAP_CNTL2`, luma/chroma search and hit registers, `UVD_MPC_CNTL`, pitch, mux, ALU, perf, and indirect-index/data fields.
- RBC decoder and semaphore fields under `uvd0_uvd_rbcdec`: `UVD_RBC_IB_SIZE`, `UVD_RBC_RB_CNTL`, `UVD_RBC_RB_RPTR_ADDR`, `UVD_RBC_VCPU_ACCESS`, `UVD_FW_SEMAPHORE_CNTL`, `UVD_RBC_*WPTR*`, `UVD_SEMA_*`, `UVD_ENGINE_CNTL`, `UVD_RBC_BUF_STATUS`, and `UVD_RBC_SWAP_CNTL`.
- LMI/ADP memory-interface fields under `uvd0_lmi_adpdec`: many 64-bit BAR low/high register field macros, `UVD_ADP_ATOMIC_CONFIG`, `UVD_LMI_ARB_CTRL2`, `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`, `UVD_LMI_VCPU_NC_VMIDS_MULTI`, latency counter/control registers, and the beginning of `UVD_LMI_SPH`.

Most single-word registers expose one full-width field, for example `__DATA__SHIFT 0x0` with `__DATA_MASK 0xFFFFFFFFL`, while packed control/status registers expose multiple narrow fields.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is compile-time only:

1. A C source or another AMDGPU header includes this generated header.
2. Driver code references a field macro while preparing a register write, masking a read value, or testing status bits.
3. The C preprocessor substitutes the numeric shift or mask literal.
4. The compiler sees only arithmetic/constants in the consuming source.

The implicit flow is register-programming flow in consumers. For example, command/mailbox macros define fields used for host-to-VCPU messages, interrupt macros define fields used by interrupt enable/status/ack code, and ring/VCPU/LMI macros define the layout for queue, firmware, and memory-interface setup. This chunk itself does not sequence those operations.

## State Model

The chunk has no C variables, structs, storage, or mutable state. It represents hardware state layout:

- CGC and reset fields model clock-gating, clock status, reset, and power-state bits.
- Interrupt fields model enable, status, acknowledgment, routing, and master interrupt state.
- Ring-buffer fields model base addresses, sizes, write-pointer polling, arbitration, and swap/byte-order configuration.
- VCPU cache and non-cache fields model firmware-visible memory regions and VCPU control/status bits.
- MPC/RBC fields model decode pipeline buffering, indirect access, semaphore, and command submission register layouts.
- LMI BAR fields model 64-bit memory base-address register pairs by splitting low 31:0 and high 63:32 portions.
- VMID and latency fields model memory access identity and performance/latency monitoring state.

Because these are bit definitions for memory-mapped hardware registers, correctness depends on exact alignment with the VCN 4.0.0 hardware specification and the companion address headers.

## Dependencies

Direct dependencies are minimal:

- The C preprocessor must accept large `#define` macro sets.
- Consumers must include matching VCN 4.0.0 register address definitions, typically generated headers adjacent to this file.
- Consumers usually depend on AMDGPU register helpers/macros that combine these `_MASK` and `__SHIFT` constants into values or extract fields from register reads.

There are no local includes, no function calls, and no type dependencies in this chunk. The dependency is semantic rather than syntactic: macro names must match the register names used by driver code and the companion offset/header files.

## Risks And Edge Cases

- Boundary split risk: line 2277 starts after the beginning of `SCM_SUVD_CGC_CTRL`; line 4742 stops before the end of `UVD_LMI_SPH`. A merged report must join these with adjacent chunks to avoid treating partial blocks as complete.
- Generated-header drift: these constants are likely generated from hardware register descriptions. Manual edits or generator/version mismatch could silently corrupt register programming.
- Bit-width sensitivity: masks use `L`-suffixed constants and include high-bit masks such as `0x80000000L`, `0xF8000000L`, and full-width `0xFFFFFFFFL`. Consumer arithmetic must avoid signedness assumptions when using these in 32-bit register operations.
- Repetition risk: several CGC control blocks have nearly identical field layouts. Copy/paste or generator mistakes can be hard to spot because names differ while shifts and masks repeat.
- Low/high BAR pairing risk: many 64-bit BAR registers are represented as separate `_LOW` and `_HIGH` register fields. Consumers must program matching pairs consistently and in the correct hardware-required order.
- W1C/status ambiguity: interrupt/status/ack and semaphore timeout fields expose bit layout only. The macros do not encode whether a field is write-one-to-clear, read-only, sticky, or requires special sequencing.
- Hardware generation specificity: using these masks with a different VCN generation could compile cleanly but program wrong bits.

## Unresolved Cross-Chunk References

- `SCM_SUVD_CGC_CTRL` starts before this chunk. Its earliest shift definitions and comment header are in the previous chunk.
- `SAOE_SUVD_CGC_CTRL` immediately precedes this chunk and shares the same SUVD CGC-control field pattern, useful for comparing repeated clock-gating layouts.
- `UVD_LMI_SPH` continues after line 4742. This chunk only includes `ADDR`, `STS`, and `STS_VALID` shift definitions before the boundary; the rest of its masks and later LMI control registers are in the next chunk.
- Register offsets, reset values, access attributes, and enum meanings are not present in this `_sh_mask.h` chunk. They must be resolved from companion generated VCN 4.0.0 headers and/or hardware documentation.
- Consumer-side sequencing for firmware boot, ring setup, interrupt service, semaphore handling, and LMI programming is outside this header and must be researched in AMDGPU VCN implementation sources.



### chunk_d51cc1c02da0_0003 lines 4743-7295

# Chunk Research: chunk_d51cc1c02da0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`  
Line range: 4743-7295

## Scope

This chunk is a generated AMD VCN 4.0.0 register shift/mask header slice. It contains only preprocessor constants for bitfield shifts and masks: there are no C functions, structs, variables, or executable statements.

The requested range starts inside the `UVD_LMI_SPH` bitfield group, covers the tail of LMI control/status fields, then complete JPEG decode/JRBC/JMI/JPEG-common/clock-gating/power-management/ring-buffer/MMSCH blocks. It ends inside the first low BAR definition of the next `uvd0_slmi_adpdec` address block.

## APIs and Macro Surface

The public API surface is the generated macro namespace consumed by AMDGPU VCN/JPEG/MM scheduler code. Each hardware register field is represented by a pair of compile-time constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit position used when packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to isolate or update that field.

Major macro families visible in this range:

- Lines 4743-4975: tail of LMI/SPH plus `UVD_LMI_VCPU_CACHE_VMID`, `UVD_LMI_CTRL2`, `UVD_LMI_URGENT_CTRL`, `UVD_LMI_CTRL`, `UVD_LMI_STATUS`, LMI perf counters, ADP byte-swap controls, RBC VMID fields, MC credit fields, indirect ADP index/data, prefetch controls, MIF reference BAR fields, and `VCN_RAS_CNTL`.
- Lines 4976-5238, `uvd0_jpegnpdec`: JPEG engine control, JPEG ring-buffer base/write/read/size, decode counters, SPS metadata, timers, scratch, interrupt enable/status bits, tier controls/status, output-buffer pointers, pitch fields, GFX8/GFX10 tiling/address configuration, output XY, generic command/data/index/data registers, and JPEG soft reset.
- Lines 5239-5356, `uvd0_uvd_jrbc_dec`: JPEG ring-buffer controller fields for write/read pointers, ring control, IB size, urgent control, reference data, conditional-read timers, soft reset, status/error/interrupt bits, RB/IB buffer status, preempt command/fence data, ring size, and scratch.
- Lines 5357-5928, `uvd0_uvd_jmi_dec`: JPEG memory-interface controls for urgent behavior, JPEG and encoded-JPEG page-fault control, JMI/LMI/JRBC/JPEG/EJRBC/scaler controls, drop and memcheck clamping fields, VMIDs, safe address fields, latency/perfmon counters, clean status, numerous 64-bit BAR low/high pairs for JPEG/JRBC/EJPEG/scaler/atomic/fence paths, swap controls, JMI control/atomic fields, RAS controls, and JPEG2 page-fault control.
- Lines 5929-6155, `uvd0_uvd_jpeg_common_dec`: JPEG common soft-reset status, system interrupt enable/status/ack, memcheck interrupt enable/status/ack, master interrupt enable, IH control, and JRBBM arbitration control.
- Lines 6156-6276, `uvd0_uvd_jpeg_common_sclk_dec`: JPEG clock-gating gate/control/status fields, common/decoder/JPEG2/encoder memory clock-gating controls, soft reset 2, and JPEG perf-bank configuration/event/count fields.
- Lines 6277-6929, `uvd0_uvd_pg_dec`: power-gating FSM config/status, power status, JPEG power status, indirect PG access, harvesting status, dynamic power-gating LMA controls/data/mask/pause, scratch registers, firmware version, page-fault status/clear masks, address config fields, general-purpose counter controls, VCLK/DCLK DS controls, timestamp counters, `VCN_FEATURES`, GPU IOV/RAS status, PMI arbitration RAS control, scratch 15-32, version fields, doorbell controls, aggregate doorbell controls/masks, ring enable and write-pointer control, multiple ring read/write pointer fields, and `UVD_DPG_LMA_CTL2`.
- Lines 6930-7280, `uvd0_mmsch_dec`: MMSCH microcode/SRAM address/data fields, VF/DB/context SRAM offsets, interrupt/status/ack fields, VF VMID/context/GPCOM/mailbox fields, scheduler control, noncache windows, process state, last memory access tracking, scratch registers, GPUIOV scheduler/cmd/status/vm-busy/active-function/data-word groups for instances 0-2, context descriptors, VFID FIFO head/tail fields, NACK status, mailbox data, and VM busy status.
- Lines 7281-7295, start of `uvd0_slmi_adpdec`: first two complete MMSCH noncache BAR pairs for NC0/NC1 and the start of `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated hardware-register ordering grouped by address-block comments.

That ordering still matters to downstream code:

- Driver code includes this header with the matching `vcn_4_0_0_offset.h` register offsets, then combines offset macros with these shift/mask macros in MMIO read/modify/write paths.
- Control sequences such as VCN/JPEG boot, suspend, resume, ring setup, reset, page-fault handling, interrupt setup, and power-gating are implemented outside this header. This chunk provides the bit positions those flows use.
- Repeated instance groups encode control-flow choices made elsewhere. For example, driver code chooses between base VCN rings, JPEG/EJPEG rings, UMSCH rings, audio rings, MMSCH GPUIOV instance 0-2, or JPEG/JPEG2 memory paths by selecting the corresponding macro family.

Repository search confirms several visible fields are used by nearby AMDGPU code, including `UVD_LMI_CTRL2__RE_OFLD_MIF_WR_REQ_NUM__SHIFT`, `UVD_LMI_CTRL2__STALL_ARB_UMC_MASK`, `VCN_RB_ENABLE__RB1_EN_MASK`, `VCN_RB_ENABLE__AUDIO_RB_EN_MASK`, and `UVD_JRBC_RB_CNTL__RB_NO_FETCH_MASK`.

## State and Data Semantics

The macros describe hardware-visible MMIO state, not C-owned state. Important state categories in this chunk include:

- LMI and memory-interface state: coherency enables, urgent/stall controls, CRC controls, MC/UMC clean/idle status, MC credits, byte-swap policy, VMIDs, BAR low/high address halves, page-fault controls, safe-address/memcheck fields, latency counters, perf counters, and clean-status bits.
- JPEG decode/JPEG2/encoded-JPEG state: request enables, ring-buffer pointers and sizes, output-buffer pointers, pitch and tiling/address modes, decode/tier counters, SPS metadata, generic command/data ports, interrupts, reset, preemption, fence data, page-fault status, and power/clock-gating fields.
- JRBC and generic ring-buffer state: no-fetch and read-pointer-write enables, pre-write timers, RB/IB sizes, conditional read timers, buffer-valid/read/write address status, job-done/error/trap/preempt status, and interrupt enable/ack bits.
- Power-management state: PG FSM per-subblock config/status, UVD/JPEG power mode/status, dynamic power-gating pause request/ack bits, LMA access controls, VCLK/DCLK deep-sleep controls, clock gate status, memory light/deep/shutdown controls, and harvesting disable flags.
- Error and reliability state: VCN/JMI/RAS control/status bits, page-fault occurred/clear fields, GPU IOV status, MMSCH fatal-error flags, JPEG RAS status, memcheck interrupt sources, and NACK status.
- Scheduler and virtualization state: MMSCH microcode and SRAM access windows, VF VMID/context/GPCOM/mailbox fields, scheduler control fields, noncache windows, GPUIOV command execution/status/vm-busy/active-function fields, per-instance scheduler blocks, and VFID FIFO pointers.
- Doorbell and ring state: `VCN_*_DB_CTRL` and `VCN_AGDB_*` expose offset/enabled/hit fields; `VCN_RB_ENABLE` and `VCN_RB_WPTR_CTRL` enable ring engines and write-pointer client-side behavior; read/write pointer macros expose RB, output, audio, and RBC pointer fields.

Most `*_64BIT_BAR_LOW` and `*_64BIT_BAR_HIGH` groups are full-width 32-bit halves of 64-bit hardware addresses. VMID fields are usually 4-bit masks. Ring pointers and sizes in this slice commonly shift by 4 and mask high enough to imply alignment requirements enforced by hardware and driver code.

## Dependencies

This header slice depends on the generated AMD VCN register model and is not useful by itself. Key dependencies are:

- The matching VCN 4.0.0 offset header that defines `mm...` register addresses for the same register names.
- AMDGPU SOC15/MMIO helper macros that perform register read/write/update operations using offsets and field masks.
- Runtime VCN/JPEG/MMSCH code in `drivers/gpu/drm/amd/amdgpu`, including VCN 4.x setup paths, JPEG ring setup, and `umsch_mm_v4_0.c`.
- Adjacent chunks of this same header for field groups split at the requested line boundaries.
- Hardware/firmware contracts for MMSCH microcode, GPUIOV mailbox command formats, ring-buffer semantics, VMID meaning, page-fault handling, power-gating handshakes, and RAS interrupt behavior.

## Risks and Edge Cases

- The file is generated hardware ABI. A wrong shift or mask can compile cleanly but corrupt MMIO programming at runtime.
- The range begins mid-register: line 4743 is `UVD_LMI_SPH__STS_OVERFLOW__SHIFT`, while earlier `UVD_LMI_SPH` shifts are in the preceding chunk.
- The range ends mid-register: line 7295 defines only `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW__BITS_31_0__SHIFT`; its mask and the high half are outside this chunk.
- Some generated names contain spelling artifacts such as `FUNCTINO_ID`/`NEXT_FUNCTINO_ID` in MMSCH GPUIOV command-control fields. Consumers must use the generated spelling exactly.
- Many fields are write-one/ack/clear/status style by naming convention (`*_ACK`, `*_CLEAR`, `*_OCCURED`, `*_HIT`, `*_READY`, `*_BUSY`). The header does not encode access type, so callers need the hardware programming sequence.
- Repeated ring, doorbell, JPEG/JPEG2, JRBC/EJRBC, and MMSCH GPUIOV groups are easy to confuse because they differ mainly by prefix or instance suffix.
- Several control fields imply ordering constraints outside the header: reset/status polling, power-gating request/ack, page-fault clear after status capture, ring no-fetch before pointer writes, and interrupt ack after status read.
- BAR high/low pairs are exposed as independent 32-bit fields. Runtime code must handle address splitting, ordering, and any required alignment consistently.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `UVD_LMI_SPH` and earlier LMI/cache/VMID groups that lead into this range.
- The following chunk is needed to complete `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW`, the rest of the `uvd0_slmi_adpdec` noncache BAR/VMID fields, and any later VCN 4.0.0 shift/mask definitions.
- Matching offset definitions are required to map every `UVD_*`, `VCN_*`, `JPEG_*`, `JRBBM_*`, and `MMSCH_*` shift/mask macro to an MMIO address.
- Runtime users outside this header should be cross-referenced in a merged report to explain actual programming flows for VCN boot/reset, JPEG ring operation, UMSCH/MMSCH scheduling, power management, page-fault handling, interrupts, and RAS.
- Hardware access semantics such as read-only/write-one-to-clear/reserved bits are not fully visible in this generated mask slice and require register documentation or driver usage review.


### chunk_bc63a7d99381_0004 lines 7296-8937

# Chunk Research: chunk_bc63a7d99381_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`
Line range: 7296-8937

## Scope

This chunk is a generated-style register field header segment for AMD VCN 4.0.0. It contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` values for register fields. There are no functions, structs, enums, storage objects, direct I/O operations, or executable control flow in this range.

The range begins mid-register at `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW__BITS_31_0_MASK`, continues through MMSCH/LMI, context-indirect, LMI adapter indirect, UMSCH, MES, and hypervisor VMID register field definitions, and ends with `VCN_MES_MDBOUND_HI` plus the file-closing `#endif`.

## APIs and Register Groups

The public API surface is the macro naming contract used by AMDGPU register programming code:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit offset for a field.
- `REGISTER__FIELD_MASK` gives the already-positioned field mask.
- Most field values are 32-bit masks with an `L` suffix; several full-register data fields use `0xFFFFFFFFL`.

Major groups in this chunk:

- `UVD_LMI_MMSCH_NC*_64BIT_BAR_*`, `UVD_LMI_MMSCH_NC_VMID`, `UVD_LMI_MMSCH_CTRL`, `UVD_MMSCH_LMI_STATUS`, and `VCN_RAS_CNTL_MMSCH` define MMSCH non-cacheable BAR halves, per-channel VMIDs, coherency/VM/drop/swap controls, clean status bits, and RAS control bits.
- `addressBlock: uvdctxind` covers context-indirect clock/memory power controls, software scratch registers, and IH semaphore fields. `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, and `UVD_CGC_MEM_SD_CTRL` expose light sleep, deep sleep, and shutdown enables for LMI, MPC, MPRD, WCB, UDEC subblocks, SYS, VCPU, MIF, LCM, MMSCH, and MPC1.
- `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15` are full 32-bit scratch fields.
- `UVD_IH_SEM_CTRL` exposes semaphore request/grant/failure, auto-release, and soft-reset fields.
- `addressBlock: lmi_adp_indirect` covers LMI CRC registers, swap controls, and memcheck interrupt enable/status/ack definitions.
- `UVD_MEMCHECK_*` and `UVD_MEMCHECK2_*` define error interrupt fields for SYS and VCPU paths. The first set covers RE/IT/MP/DB/DBW/CM/MIF/VCPU/SRE and selected read errors; the second set carries additional read/error channels such as CM_RD, DB_RD, MIF_RD, IDCT_RD, MPC_RD, LBSI_RD, RBC_RD, BSP2/BSP3, SCLR/SCLR2, and PREF.
- `VCN_UMSCH_*` and `UVD_UMSCH_*` define UMSCH MES UTCL1 behavior, busy status, ring buffer base/size/pointers, master interrupt control, IH context, clock gating, memory power controls, internal register violation reporting, GPUVM force bits, debug indexing/data, UTCL2/TCIU debug status, and MES reset.
- `VCN_MES_*` defines MES boot/interrupt vectors, MES control, pipe priority, scratch access, RISC-V-like machine state registers, instruction/data cache controls, time/cycle counters, identity registers, general-purpose low/high register pairs, local aperture/base/mask registers, perf counter control, pending interrupts, privilege level and violation status, interrupt data slots 16-31, data-cache aperture table entries 0-15, instruction/data base and bound registers, and cache policy/VMID controls.
- `VCN_HYP_ME1_PIPE*_VMID_CNTL` defines hypervisor-visible VMID allowed/default fields for ME1 pipes 0 and 1.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time inclusion:

1. A C translation unit includes this header, usually alongside address-offset headers for the same ASIC.
2. Driver code combines these shift/mask constants with register offsets and MMIO/indirect-register helpers.
3. Preprocessor substitution provides field positions for read-modify-write sequences, status polling, interrupt acknowledgment, cache operations, VMID setup, and reset/clock-gating control.

The only conditional/preprocessor structure visible here is the closing `#endif` at the end of the file. The opening include guard is outside this chunk.

## State Represented

This chunk describes hardware state, not software-owned memory state.

- Address and aperture state: BAR low/high halves, MES instruction/data base and bound registers, local aperture registers, local instruction/scratch apertures, and 16 data-cache aperture base/mask/control triplets.
- VM and privilege state: MMSCH NC VMIDs, MES IC/DC VMIDs, hypervisor pipe VMID allowed/default fields, privilege level, GRBM privilege level, and violation status fields.
- Power and clock state: CGC controls, memory light/deep/shutdown enables, dynamic clock ramp bits, UMSCH clock gating and memory power control fields.
- Interrupt and error state: memcheck enable/status/ack fields, UMSCH system interrupt enable/status/ack/source bits, MES interrupt registers, pending interrupt register, and IH control/context fields.
- Processor/MES execution state: program counter start, interrupt vector/routine start, MES control halt/step/reset/active bits, machine status/exception/pending-interrupt registers, cycle/time/instret counters, identity registers, scratch and general-purpose register windows.
- Debug and diagnostics state: LMI CRC registers, UMSCH debug index/data, internal register violation reporting, MES debug interrupt instruction pointer, perf counter select, and header dump.

## Dependencies

This header segment depends on consumers knowing:

- The corresponding register address definitions, typically from the matching `vcn_4_0_0_offset.h` or related ASIC offset headers.
- AMDGPU MMIO and indirect register access helpers that apply these masks and shifts.
- The register programming sequence for VCN, UMSCH, MMSCH, and MES blocks; these macros alone do not define valid ordering.
- Hardware semantics for write-one-to-clear or write-one-to-ack status fields. The macro names distinguish `*_STAT`, `*_STATUS`, and `*_ACK`, but the header does not encode access type.
- Existing AMDGPU conventions for composing field values, such as masking and shifting values before register writes.

## Risks and Edge Cases

- The chunk begins in the middle of the `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW` definition group; the matching comment and shift define are in the previous chunk. A merged report must not infer that the register has only a mask.
- Many full-width fields use `0xFFFFFFFFL`. On unusual build targets where `long` width or signedness assumptions matter, consumers should still treat these as 32-bit register masks.
- Several registers are split into low/high halves with different alignment masks, for example MES IC base low starts at bit 12, DC/local base lows start at bit 16, and high halves often expose only 16 or 30 bits. Incorrect pairing can silently corrupt addresses.
- Status and ack registers have nearly identical field layouts. Using `*_ACK` masks when reading status, or writing status masks directly without understanding write semantics, can drop or fail to clear hardware events.
- `UVD_MEMCHECK_SYS_INT_EN` enable bits do not map one-to-one with every low/high status bit; status and ack registers often split a single enable domain into low/high error bits.
- `UVD_MEMCHECK2_SYS_INT_*` and `UVD_MEMCHECK2_VCPU_INT_*` share field names but not all mask positions. For example SYS and VCPU variants place BSP/SCLR/PREF bits differently, so code should not reuse masks across register families by field-name similarity.
- `VCN_MES_DC_OP_CNTL` contains both `DEPRECATED` and misspelled `DEPRACATED` fields. Consumers must preserve the exact macro spelling used by the generated header.
- Ring buffer fields `VCN_UMSCH_RB_SIZE`, `VCN_UMSCH_RB_RPTR`, and `VCN_UMSCH_RB_WPTR` all expose a field named `WPTR`; this may be generated nomenclature rather than semantic clarity and should be cross-checked against address/register docs before interpreting size or read-pointer state.
- Control bits such as `MES_HALT`, `MES_STEP`, pipe reset/active flags, cache invalidate/prime controls, and UMSCH reset/force bits can affect live firmware execution. Register writes require sequencing outside this header.

## Unresolved Cross-Chunk References

- The opening include guard and earlier register definitions are outside this range; this chunk only shows the closing `#endif`.
- The prior chunk contains the start of `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW` and likely earlier MMSCH NC BAR definitions for channels before NC2.
- The associated offset/address header is required to map these shift/mask macros to actual MMIO addresses.
- Runtime users of these macros are outside this file; identifying exact initialization, interrupt handling, reset, and cache-control call sites requires searching AMDGPU VCN 4.0.0 implementation files.
- Access semantics for ack/status/clear, reserved bits, reset values, and legal programming order are not present in this generated mask header and must come from hardware documentation or driver usage patterns in other chunks/files.

