# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_150993da6ba1_0001: lines 1-2378
- chunk_b85ad9ce45d4_0002: lines 2379-4710
- chunk_74743689c888_0003: lines 4711-7205
- chunk_a37b0cf68c2c_0004: lines 7206-8262

## Synthesized Findings

### chunk_150993da6ba1_0001 lines 1-2378

# Chunk Research: chunk_150993da6ba1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Line range: 1-2378

## Scope

This chunk is the opening slice of the generated VCN 5.3.0 register field mask header. It contains the AMD/MIT-style license, the start of the include guard `_vcn_5_3_0_SH_MASK_HEADER`, address-block comments, and 2,181 C preprocessor definitions for register field shifts and masks.

There are no C functions, structs, enums, inline helpers, or executable statements in this range. The API surface is macro data: `REGISTER__FIELD__SHIFT` constants identify the low bit position of a hardware field, and `REGISTER__FIELD_MASK` constants identify the field mask inside a 32-bit register value.

## APIs And Data Defined

The visible definitions cover three address blocks and several large register families:

- `uvdctxind` begins the file and defines memory clock-gating/power-gating control fields: `UVD_CGC_MEM_CTRL`, `UVD_CGC_CTRL2`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`, `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`, and `UVD_IH_SEM_CTRL`.
- `lmi_adp_indirect` defines local memory interface and memory-check fields: `UVD_LMI_CRC*`, `UVD_LMI_SWAP_CNTL2`, first- and second-level `UVD_MEMCHECK_*_INT_{EN,STAT,ACK}` blocks for system and VCPU interrupt reporting/acknowledgment.
- `uvd_uvd_pg_dec` defines VCN/UVD power, DPG, scratch, doorbell, ring, feature, error, counter, and status fields. Examples include `UVD_IPX_DLDO_CONFIG`, `UVD_IPX_DLDO_STATUS`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_DPG_LMA_*`, `UVD_SCRATCH1` through `UVD_SCRATCH15`, `UVD_FREE_COUNTER_REG`, VCPU cache base/VMID fields, `UVD_REG_FILTER_EN`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_FW_VERSION`, `UVD_PF_STATUS`, `VCN_FEATURES`, `VCN_UMSCH_CNTL`, JPEG/RB doorbell controls, AGDB controls/masks, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, and many ring read/write pointer registers.
- `uvd_uvddec` starts at line 1375 and defines decode/clock-gating fields. The chunk includes `UVD_TOP_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_CTRL`, and a repeated SUVD clock-gating layout for `AVM`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, and the beginning of `SMP_SUVD_CGC_GATE`.

The repeated SUVD clock-gating blocks share a 32-bit layout for decode subblocks and codec paths, including `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264, HEVC, VP9, AV1, FBC, EFC, SAOE, IME, SITE, and SMPA-related gates. The final visible register, `SMP_SUVD_CGC_GATE`, is incomplete in this chunk: lines 2332-2378 include all shifts and masks only through `SCLR_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is normal header inclusion guarded by `_vcn_5_3_0_SH_MASK_HEADER`.

Consumers use these macros indirectly in register-programming flows:

1. Include `vcn_5_3_0_offset.h` for register addresses and this header for field masks/shifts.
2. Build or decode 32-bit register values with shift/mask expressions, AMDGPU register helper macros, or direct `WREG32*`/`RREG32*` operations.
3. Write those values to VCN/JPEG/UVD MMIO registers or poll/read back status fields.

The field groups in this chunk support flows for memory low-power modes, interrupt-status cleanup, LMI CRC/swap/memcheck diagnostics, VCN dynamic power gating, JPEG power state, firmware/version/status reporting, ring/doorbell setup, AGDB routing, VCPU error reporting, performance counters, and decode block clock gating.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes itself. Its constants describe mutable hardware state:

- Clock and memory power state bits gate LMI, MPC, MPRD, WCB, UDEC, SYS, VCPU, MIF, LCM, MMSCH, MPC1, and SUVD codec/decode subblocks.
- Interrupt status and acknowledgment fields represent hardware-reported memory-check errors for decode, JPEG, doorbell, cache, DMA, and related VCN paths.
- DPG and DLDO fields control or report VCN/JPEG power gating, local-memory access, pause state, and power-status transitions.
- Scratch, firmware version, PF status, GPU IOV status, and feature registers expose firmware/virtualization/status data to driver code.
- Ring and doorbell fields describe hardware command queues and write-pointer behavior for JPEG, RB1-RB4, UMSCH, audio, output, and RBC rings.
- Error-detection and address-bound registers describe VCPU protected ranges and violation/error metadata.

Because this is generated-style compile-time data, the main effect of a bad definition is not local memory corruption in this file. It is silent hardware misprogramming in consumers that preserve, clear, set, or poll the wrong bit.

## Dependencies

- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h`; this chunk supplies field layout only, not MMIO addresses.
- The exact VCN 5.3.0 consumer found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.c`, which includes both `vcn_5_3_0_offset.h` and `vcn_5_3_0_sh_mask.h`.
- `jpeg_v5_3_0.c` visibly uses some macros from this chunk, including `UVD_IPX_DLDO_CONFIG_ONO1__ONO1_PWR_CONFIG__SHIFT`, `UVD_IPX_DLDO_STATUS__ONO1_PWR_STATUS_*`, `UVD_JPEG_POWER_STATUS__JPEG_POWER_STATUS_MASK`, `UVD_JPEG_POWER_STATUS__JPEG_PG_MODE_MASK`, and `VCN_JPEG_DB_CTRL__OFFSET__SHIFT`/`EN_MASK`.
- Register access depends on AMDGPU/SOC15 helper APIs such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, and `SOC15_WAIT_ON_RREG`, plus the generated `reg...` names from the offset header.
- Similar macro names appear in other VCN/UVD generations. These names are not interchangeable contracts; the numeric masks and available fields must be treated as VCN 5.3.0-specific data.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A single incorrect shift or mask can change power-gating, interrupt, ring, doorbell, or decode clock-gating behavior without causing a compile error.
- Macro spelling is part of the C API. Token-pasting helpers and direct references require the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- Many fields are one-bit enables/status flags, but some are multi-bit ranges and some cover the full 32-bit register. Consumers must apply both the mask and shift rather than assuming boolean fields.
- Repeated ring, scratch, AGDB, and SUVD clock-gating blocks must remain aligned by instance suffix and subblock prefix. Copy/paste drift across repeated definitions would compile but target the wrong queue, mask slot, or clock gate.
- Interrupt `STAT` and `ACK` layouts are closely related but not semantically identical in use; treating status bits as writable controls or ack bits as passive status would be a driver bug.
- The chunk starts at the include guard but does not include the closing `#endif`; validators must account for file-level structure outside this range.
- The chunk ends mid-register. Completeness checks on `SMP_SUVD_CGC_GATE` require the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2378 complete `SMP_SUVD_CGC_GATE`, beginning with `SMP_SUVD_CGC_GATE__UVD_SC_MASK` and continuing through the remaining masks up to `SMPA_MASK`.
- The next chunk also starts the following `SRE_SUVD_CGC_GATE` register family; any merged per-file summary should connect this chunk's repeated SUVD clock-gating pattern with later subblock instances.
- The closing include guard and later VCN/JPEG/UVD register field families are outside this chunk.
- The matching offsets, base-index metadata, and absolute register addresses are outside this file in `vcn_5_3_0_offset.h`.
- Runtime semantics for the fields are implemented in driver files such as `jpeg_v5_3_0.c` and potentially shared VCN/JPEG helper code outside this chunk; this header alone does not show when each register is read, written, or polled.


### chunk_b85ad9ce45d4_0002 lines 2379-4710

# Chunk Research: chunk_b85ad9ce45d4_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Line range: 2379-4710

## Scope

This chunk is a generated AMD VCN 5.3.0 register shift/mask header slice. It contains no executable C functions, structs, enums, or mutable objects. Its public API is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, used by AMDGPU code to compose, update, decode, or poll VCN/UVD hardware registers.

The chunk starts in the middle of the `SMP_SUVD_CGC_GATE` mask list, then covers complete `SRE_SUVD_CGC_GATE` and `UVD_SUVD_CGC_GATE` groups. It ends after `UVD_ENC_PIPE_BUSY` and immediately before the next `UVD_FW_POWER_STATUS` group.

## APIs And Register Groups

The visible API surface is register-field constants for these broad areas:

- SUVD clock-gating gate registers: tail of `SMP_SUVD_CGC_GATE`, plus `SRE_SUVD_CGC_GATE` and `UVD_SUVD_CGC_GATE`. These expose gate bits for blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264/HEVC/VP9/AV1 subblocks, `FBC_PCLK`, `FBC_CCLK`, and `SMPA`.
- Secondary SUVD clock-gating gate registers: `AVM`, `DBR`, `ENT`, `IME`, `SAOE`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, and `UVD` variants of `*_SUVD_CGC_GATE2`. These all share fields for `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, `SIT_NXT_*`, `SMPN_*`, and `MPCMIF`.
- SUVD clock-gating control registers: `AVM`, `DBR`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, and `UVD` variants of `*_SUVD_CGC_CTRL`. These define `*_MODE` bits for legacy and newer subblocks, plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- Global clock-gating control: `UVD_CGC_CTRL3` exposes a clock-off delay field and mode bits for `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, `PPU`, `SMPATN`, `DRM`, and `VIDEO_ATOMIC`.
- GPCOM register fields: `UVD_GPCOM_VCPU_DATA0`, `UVD_GPCOM_VCPU_DATA1`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0`, and `UVD_GPCOM_SYS_DATA1`. The data registers are full 32-bit payloads; the SYS command register includes `CMD_SEND`, command payload bits, and `CMD_SOURCE`.
- VCPU, SUVD, encoder, master, and system interrupt registers: enable/status/ack groups for `UVD_VCPU_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, `UVD_MASTINT_EN`, and `UVD_SYS_INT_*`.
- Job/context/ring-buffer registers: `UVD_JOB_DONE`, `UVD_CBUF_ID`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_NO_OP`, ring base/size groups for RB 1-4, output RB, and audio RB, plus `UVD_RB_ARB_CTRL`.
- IOV and context-window helpers: `UVD_IOV_ACTIVE_FCN_ID`, `UVD_IOV_MAILBOX`, `UVD_IOV_MAILBOX_RESP`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CXW_WR`, and related interrupt-id/context-id fields.
- Legacy decode setup and scratch registers: MPEG2, pitch/width/height/base placeholder fields, `UVD_MPRD_INITIAL_XY`, `UVD_MPEG2_CTRL`, DXVA buffer sizing, `UVD_SCRATCH_NP`, clock-switch handshake, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.
- Extended status/interrupt registers: `UVD_VCPU_INT_STATUS2`, `UVD_VCPU_INT_ACK2`, `UVD_VCPU_INT_EN2`, `UVD_SUVD_CGC_STATUS2`, and `UVD_SUVD_INT_{STATUS,EN,ACK}2`.
- Status and busy registers: `UVD_STATUS` reports RBC/VCPU/fill/GPCOM/DRM/SYS request state, while `UVD_ENC_PIPE_BUSY` exposes per-pipeline encoder busy bits across IME/SMP/SIT/SDB/ENT/LCM/MDM/MIF/CDEFE/SAOE paths.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is imposed by consumers that include the matching offset header and use these masks with register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_P`, `SOC15_WAIT_ON_RREG`, or packet emission code.

Typical hardware-side sequences implied by the fields are:

- Clock-gating setup reads a CGC gate/control register, sets or clears selected block masks, and writes the value back.
- Interrupt handling enables a bit in an `*_INT_EN` register, reads a parallel `*_INT_STATUS` bit, then writes the corresponding `*_INT_ACK` bit to clear or acknowledge it.
- GPCOM command paths write data words, set a command/send bit, and later observe status or interrupt bits.
- Ring-buffer initialization writes aligned low/high base addresses and size fields for decode, output, and audio rings.
- Status polling checks `UVD_STATUS`, `UVD_SUVD_CGC_STATUS2`, or `UVD_ENC_PIPE_BUSY` bits before power, reset, ring, or workload transitions.

Those behaviors are not implemented here; this file only defines the bit positions and masks for hardware register ABI consumers.

## State And Data Model

This chunk owns no state. It models state as 32-bit hardware register fields:

- Most fields are single-bit flags, with mask values exactly matching `1 << SHIFT`.
- Some fields are packed bit ranges, including interrupt functional lanes such as `SRE_FUNC_INT`, `SIT_FUNC_INT`, `SMP_FUNC_INT`, `SCM_FUNC_INT`, `SDB_FUNC_INT`, `SMPA_FUNC_INT`, and `SDB_AV1_FUNC_INT`.
- Ring base low fields begin at bit 6 and ring size fields begin at bit 4, so consumers must provide values aligned to the hardware requirements represented by those low-bit-zero masks.
- Scratch, context, mailbox, and many legacy decode placeholder fields expose full 32-bit data payloads.
- `UVD_STATUS` contains reserved or filler bit ranges named `FILL_0` and `FILL_1`; those are visible masks but should not be treated as normal driver-owned state without hardware documentation.

## Dependencies

These macros depend on the corresponding VCN 5.3.0 offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h`, to map register names such as `regUVD_STATUS` or `regUVD_GPCOM_*` to MMIO addresses. The shift/mask header itself includes no files and declares no types.

Known consumers include VCN/JPEG AMDGPU driver code that includes `vcn/vcn_5_3_0_sh_mask.h` alongside the matching offset header. Similar VCN generation headers expose the same macro families, and older/newer VCN implementation files use these names with SOC15 register helpers for clock-gating, power, interrupt, ring, and command handling.

## Risks

- This is generated register ABI data. A wrong shift or mask silently changes hardware programming and is difficult to catch through normal unit testing.
- The repeated CGC gate/control groups are mechanically similar. A copy/generator error in one replicated block could be overlooked during review.
- The chunk begins and ends mid-file. A consumer needs earlier and later groups to understand the full VCN 5.3.0 register surface and the complete header guard context.
- Mask constants do not validate caller intent. Values can be truncated, reserved bits can be written, and alignment requirements for ring bases/sizes are only implied by the masks.
- Some field names are broad or opaque (`DUM`, `FILL_*`, `MPCMIF`, `CDEFE`, `SMPN_*`). Semantic meaning requires the hardware spec or nearby AMDGPU usage; this header only gives bit layout.
- Interrupt enable/status/ack groups are parallel but not perfectly identical. For example status groups include some report bits not present in enable/ack groups, so consumers should not blindly reuse masks across register classes.

## Unresolved Cross-Chunk References

- Lines before 2379 contain the start of `SMP_SUVD_CGC_GATE`; only its final masks are visible in this chunk.
- `UVD_GPCOM_VCPU_CMD` is not visible in this chunk, while `UVD_GPCOM_VCPU_DATA0/1` are. The command register group must be resolved from an earlier line range to document the complete VCPU GPCOM path.
- Power, reset, memory-interface, VCPU control, RBC control, and other VCN/UVD register groups used together with these fields are in other chunks.
- The next group after line 4710 is `UVD_FW_POWER_STATUS`, so firmware power-state bit definitions are outside this report.
- Offset definitions and actual AMDGPU register access call sites are outside this chunk; they determine which of these masks are used for VCN 5.3.0 runtime initialization, interrupt handling, and power management.


### chunk_74743689c888_0003 lines 4711-7205

# Chunk Research: chunk_74743689c888_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Line range: 4711-7205

## Scope

This chunk is a middle slice of the generated AMD VCN 5.3.0 shift/mask header. It contains C preprocessor definitions for VCN/UVD/JPEG register bitfields, not executable code. The range starts inside the tail of `UVD_ENC_PIPE_BUSY` mask definitions and ends at the completed `JPEG_MEMCHECK_SYS_INT_ACK2` field masks, immediately before the next register block `JPEG_MASTINT_EN`.

Within this line range there are 2,135 `#define` entries: 1,066 `__SHIFT` constants and 1,069 `_MASK` constants, plus comment markers identifying register blocks and generated address blocks. No functions, structs, enums, inline helpers, storage declarations, or include directives are defined in this chunk.

## APIs And Data Defined

The public API surface is a set of macro constants named like:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit position for a field.
- `<REGISTER>__<FIELD>_MASK`, giving the 32-bit field mask, usually as a hex literal with `L` suffix.

Major register families visible in this chunk include:

- UVD power, reset, control, and busy/status fields: tail fields for `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, and `UVD_WIG_CTRL`.
- Clock-gating and clock-status fields: `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, `CDEFE_SUVD_CGC_GATE`, `CDEFE_SUVD_CGC_GATE2`, and `CDEFE_SUVD_CGC_CTRL`.
- VCPU memory-window and firmware-side controls: `UVD_VCPU_CACHE_OFFSET0` through `UVD_VCPU_CACHE_OFFSET8`, matching cache sizes, non-cache offsets/sizes, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, trace registers, and indirect index/data fields.
- LMI and memory-interface fields: many `UVD_LMI_*_64BIT_BAR_LOW/HIGH` definitions for RE, IT, MP, CM, DB, DBW, IDCT, MPRD, RBC, LBSI, VCPU cache/non-cache windows, CENC, SRE, MIF, image-paste/privacy surfaces, scalar paths, and JPEG/JRBC buffers; plus VMID, arbitration, urgency, latency, status, performance, swap, prefetch, and page-fault-enable controls.
- JPEG ring-buffer control blocks: `UVD_JRBC1_*`, `UVD_JRBC2_*`, `UVD_JRBC0_*`, and `UVD_JRBC3_*` field masks/shifts for write/read pointers, ring control, IB size/status, urgent control, soft reset, status, preemption commands, fence data, ring size, and scratch registers.
- JPEG decode registers: `UVD_JPEG_CNTL`, ring base/pointers/size, decode counters, SPS info, restart timer, scratch, interrupt enable/status, tier controls/status, output-buffer control and pointers, pitches, tiling-surface fields, address configuration, output XY, command/data scratch, and soft reset.
- JPEG memory interface and JMI fields: `UVD_JPEG_DEC_PF_CTRL`, `UVD_LMI_JRBC_CTRL`, `UVD_LMI_JPEG_CTRL`, `JPEG_LMI_DROP`, JPEG/JRBC VMIDs and BARs, swap control, atomic controls, urgent controls, latency/performance counters, clean status, and `UVD_JMI_CNTL`.
- JPEG common interrupt and memory-check fields: `JPEG_SOFT_RESET_STATUS`, `JPEG_SYS_INT_EN`, `JPEG_SYS_INT_EN1`, `JPEG_SYS_INT_STATUS`, `JPEG_SYS_INT_STATUS1`, `JPEG_SYS_INT_ACK`, `JPEG_SYS_INT_ACK1`, `JPEG_MEMCHECK_SYS_INT_EN`, `JPEG_MEMCHECK_SYS_INT_EN1`, `JPEG_MEMCHECK_SYS_INT_STAT`, `JPEG_MEMCHECK_SYS_INT_STAT1`, `JPEG_MEMCHECK_SYS_INT_STAT2`, `JPEG_MEMCHECK_SYS_INT_ACK`, `JPEG_MEMCHECK_SYS_INT_ACK1`, and `JPEG_MEMCHECK_SYS_INT_ACK2`.

The register comments and `addressBlock:` comments are also meaningful generated metadata for humans comparing this header with the matching offset header, but they do not create C symbols.

## Control Flow

There is no direct runtime control flow. The chunk is compile-time metadata consumed by driver code that reads, writes, masks, shifts, polls, or waits on VCN/JPEG MMIO registers.

Typical consuming flow is:

1. A VCN/JPEG source file includes `vcn_5_3_0_offset.h` for register offsets and this `vcn_5_3_0_sh_mask.h` file for field layout.
2. Code reads a register with an SOC15 helper such as `RREG32_SOC15(...)` or writes it with `WREG32_SOC15(...)`.
3. The code extracts, compares, sets, or clears fields using macros from this header.
4. Polling helpers such as `SOC15_WAIT_ON_RREG(...)` compare masked register values against expected bit patterns.

Visible examples outside this chunk include `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.c`, which includes this header and uses `UVD_JRBC0_UVD_JRBC_STATUS__RB_JOB_DONE_MASK` to test/wait for JPEG ring idleness. The same file programs JRBC ring registers and JPEG LMI BARs using offsets from the paired offset header.

## State And Data Effects

This header chunk has no mutable state and performs no memory or MMIO access itself. Its constants affect hardware state only through consumers.

Consumer-visible state domains represented by these fields include:

- VCN/UVD block power-off indication, software resets, reset-status bits, WIG/AVM/ACAP resets, and MMSCH lock/reset state.
- Clock-gating state for system, decoder, UDEC, MPEG, register, RBC, LMI, IDCT, MPRD, MPC, LBSI, LRBBM, WCB, VCPU, MMSCH, CDEFE, SAOE, SRE, SIT, SMP, SDB, SCM, SDBW, IMIU, and related subblocks.
- VCPU cache and non-cache window sizing, VMID assignment, cache flushing, interrupt control, clocking, trace, sleep, and indirect-register access.
- LMI address translation and memory windows via paired low/high 64-bit BAR fields, including ring buffers, indirect buffers, reference/decoded surfaces, bitstream paths, scratch/cache regions, JPEG preemption fences, and atomic-user write targets.
- JPEG/JRBC ring and indirect-buffer state: RB/IB pointers, sizes, soft reset, busy/done/status flags, buffer full/empty flags, preemption commands, and fence payloads.
- JPEG decode output state: output buffer control, pitches, tiling metadata for GFX8/GFX10 layouts, address-mode selection, output dimensions, and command/data mailbox fields.
- Interrupt state: JPEG system interrupt enable/status/ack fields and memory-check interrupt enable/status/ack fields for high/low read/write errors across BS fetch, output buffers, DJRBC, EJRBC, PELFETCH, scalar, and BS paths.

Because the values are bit masks and shifts, the main data effect is correct bitfield packing and unpacking. A bad mask can preserve, clear, or set unrelated hardware bits; a bad shift can encode the right logical value into the wrong field.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h`; it supplies `reg...` address macros for the register names whose fields are described here.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.c` directly includes this header and is the visible VCN 5.3.0 JPEG consumer in this tree.
- Register access depends on SOC15/amdgpu helper macros and functions such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_WAIT_ON_RREG`, and `SOC15_REG_OFFSET`, plus the ASIC register base tables used by those helpers.
- IRQ source IDs for this JPEG generation are pulled from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_5_0.h` by the visible JPEG consumer.
- The semantics of many fields are coupled to firmware and hardware contracts for VCN/UVD/JPEG, especially MMSCH, VCPU, LMI, preemption, VMID, BAR, and memory-check interrupt handling.
- Nearby generated VCN headers, especially `vcn_4_0_3_sh_mask.h` and VCN 5.3.0 offset/internal headers, provide comparable generated layouts but are not interchangeable API contracts.

## Risks And Invariants

- This file is generated hardware ABI data. Numeric shifts and masks must match the ASIC register database exactly; manual edits can compile while silently corrupting MMIO behavior.
- Each `__SHIFT` value must agree with its `_MASK` width and position. The common invariant is that `(mask >> shift)` yields the field-width mask expected by consumers.
- Field names are part of the macro API. Token-pasting and direct references depend on exact spelling, register prefix, instance number, and suffix format.
- Boundary checks must account for this chunk starting mid-register: the visible `UVD_ENC_PIPE_BUSY__..._MASK` entries are the tail of a register whose shifts are in the previous chunk.
- The chunk ends just before `JPEG_MASTINT_EN`; no definitions for that next register are part of this report.
- Repeated JRBC blocks are deliberately instance-specific. `JRBC0` uses the primary JPEG ring path in the visible consumer, while `JRBC1`, `JRBC2`, and `JRBC3` provide parallel/generated register-field definitions. Copying masks between instances without preserving prefixes can point consumers at the wrong generated symbol.
- Several interrupt blocks have similarly shaped enable, status, and ack registers. Mixing `JPEG_SYS_INT_*` with `JPEG_MEMCHECK_SYS_INT_*`, or mixing `*_STAT*` with `*_ACK*`, can produce code that compiles but handles the wrong interrupt source or clears the wrong latch.
- Low/high 64-bit BAR fields are represented as separate 32-bit register fields. Consumers must program the low and high halves consistently and with the correct VMID/context state.
- Some masks cover multi-bit fields, for example command/data, timer, VMID, address, size, count, pitch, and tiling fields. Treating all masks as single-bit flags would be wrong.

## Unresolved Cross-Chunk References

- The beginning of `UVD_ENC_PIPE_BUSY` is outside this requested range. Its register comment and all visible shift definitions for the tail masks at lines 4711-4719 must be resolved from the previous chunk.
- The include guard, license header, and earlier VCN/UVD register blocks are outside this chunk, as are any generated definitions before line 4711 that may share register families with the visible definitions.
- The next block, `JPEG_MASTINT_EN`, starts immediately after line 7205 and is outside this report.
- The paired offset definitions in `vcn_5_3_0_offset.h` are required to resolve register addresses, base indices, and internal offsets; this chunk only defines bit positions and masks.
- The actual programming sequences, reset ordering, interrupt wiring, firmware handshakes, and power-management policy are outside the header and must be read in amdgpu VCN/JPEG implementation files.
- The authoritative generator input or hardware register database is not present in this chunk, so the reason for field gaps, reserved bits, and repeated instance layouts cannot be proven from this file alone.


### chunk_a37b0cf68c2c_0004 lines 7206-8262

# Chunk Research: chunk_a37b0cf68c2c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Line range: 7206-8262

## Scope

This chunk is the final segment of the generated-style AMD VCN 5.3.0 shift/mask header. It contains only C preprocessor `#define` constants for register bit fields, grouped by address-block comments. There are no functions, structs, enums, executable branches, local variables, or include directives in this range.

The chunk starts in the middle of `JPEG_MEMCHECK_SYS_INT_ACK2`: the field shifts and the first six masks for that register are immediately before line 7206, while this chunk begins with the remaining write-error masks. The chunk ends with the file-level `#endif` at line 8262.

## APIs and Macro Surface

The exported API is the standard AMD register-header field macro convention:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for pre-shifted field masks.

Consumers combine these masks with register offset macros from `vcn_5_3_0_offset.h` and AMDGPU register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC24_JPEG_DPG_MODE`, and related macros.

Major macro families in this chunk:

- JPEG interrupt and arbitration fields, lines 7206-7236: tail masks for `JPEG_MEMCHECK_SYS_INT_ACK2`, master interrupt enable/overrun fields in `JPEG_MASTINT_EN`, interrupt-handler metadata fields in `JPEG_IH_CTRL`, and `JRBBM_ARB_CTRL` drop controls.
- JPEG clock-gating, memory power, and performance fields, lines 7239-7335: `JPEG_CGC_GATE`, `JPEG_CGC_CTRL`, `JPEG_CGC_STATUS`, JPEG common/decoder/encoder CGC memory controls, `JPEG_PERF_BANK_CONF`, event selectors, and four 32-bit counter registers.
- VCN UMSCH decode fields, lines 7338-7557: UMSCH/MES control, reset, busy, AGDB write pointers, mailbox and response registers, ring-buffer base/size/read/write pointers, master interrupt/IH/sys-int fields, context ID, GPUVM/drop force controls, and MES soft reset.
- VCN MES CPRS64 decode fields, lines 7560-8097: MES program/intr/vector starts, pipe controls and priorities, interrupt state, scratch and machine CSR-like status registers, cache operation controls, cycle/time/instruction counters, GP registers, local aperture mappings, performance count control, interrupt data words 16-31, and data-cache apertures 0-15.
- VCN MES hypervisor decode fields, lines 8100-8143: instruction/data cache base aliases, VMID/cache policy/execute-disable controls, and instruction/data memory bounds.
- SMI/LMI adapter fields, lines 8146-8259: eight MMSCH non-cacheable 64-bit BAR low/high pairs, per-BAR VMIDs, MMSCH LMI control, MMSCH LMI status/error fields, active PF/VF identifier, and UMSCH LMI clean-status bits.

One direct in-tree consumer in this generation is `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.c`, which includes this header and uses the `JPEG_CGC_GATE` and `JPEG_CGC_CTRL` masks/shifts to enable or disable JPEG clock gating and DPG clock-gating setup.

## Control Flow

There is no C control flow in the chunk. The implied control flow is hardware sequencing performed by callers:

- JPEG clock-gating code reads `regJPEG_CGC_CTRL`, sets or clears `JPEG_CGC_CTRL__*_MODE` fields, then writes `regJPEG_CGC_GATE` masks to gate or ungate the JPEG decoder, encoder, JMCIF, and JRBBM clocks.
- Interrupt setup code can use `JPEG_MASTINT_EN`, `JPEG_IH_CTRL`, `VCN_UMSCH_MASTINT_EN`, `VCN_UMSCH_IH_CTRL`, and `VCN_UMSCH_SYS_INT_*` masks to configure, inspect, acknowledge, and route interrupt state.
- UMSCH/MES boot or diagnostic flows would program base addresses, ring pointers, mailbox data, cache invalidation/priming fields, reset bits, and pipe activity/halt/step controls in a hardware-defined order outside this header.
- Aperture programming is represented as repeated base/mask/control triples where callers must set base and mask values together with VMID and bypass control fields.

## State Represented

This chunk models hardware register state, not software-owned memory state.

Important state categories include:

- JPEG error and interrupt state: memory-check ACK bits for JPEG read/write errors, interrupt overrun reset/status, IH VMID/user-data/ring ID, and JRBBM request-drop controls.
- JPEG clock and memory power state: gate bits for `JPEG0_DEC`, `JPEG_ENC`, `JMCIF`, and `JRBBM`; dynamic clock mode and clock delay timers; active status bits; light-sleep/deep-sleep/shutdown/software-light-sleep enables for common, decoder, and encoder memories.
- JPEG performance state: four event selector bytes, reset/peek/concatenate/core-select controls, and four 32-bit performance counter values.
- UMSCH scheduler state: pipe ID, performance pipe selection, RAM clock-gating disable, busy bits for scratch RAM/instruction cache/data cache/load/mutex/thread/message/TC/DMA, AGDB write pointers, mailbox payloads, ring-buffer address and pointer fields, interrupt enables/status/ACK/source bits, context ID, and soft reset.
- MES execution state: program counter/vector starts, pipe reset/active bits, halt/step controls, pipe priority counters, interrupt masks/pending state, scratch/indexed data, instruction pointer, machine status/cause/bad-address/IP counters, cache operation flags, cycle/time/retired-instruction counters, vendor/arch/implementation/hart IDs, GP registers, local instruction/scratch apertures, and DC aperture table entries.
- Virtualization and memory mapping state: VMID fields, cache policy bits, execute-disable bit for instruction cache base control, data/instruction memory bounds, MMSCH non-cacheable BAR addresses, MMSCH NC VMIDs, MMSCH VM/coherency/privileged/swap/read/write/drop controls, active PF/VF ID, and LMI clean/error status.

## Dependencies

Useful interpretation depends on generated companion headers and driver code outside this chunk:

- Register offset macros such as `regJPEG_CGC_GATE`, `regJPEG_CGC_CTRL`, `regVCN_UMSCH_MES_CNTL`, `regVCN_MES_DC_APERTURE0_BASE`, `regVCN_MES_IC_BASE_LO`, `regUVD_LMI_MMSCH_CTRL`, and `regUVD_UMSCH_LMI_STATUS` are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h`.
- Runtime register access policy, locking, polling, and power-management sequencing live in AMDGPU driver files, not in this header. The visible JPEG clock-gating use is in `jpeg_v5_3_0.c`.
- UMSCH firmware and API semantics are defined elsewhere, for example in AMDGPU UMSCH MM code and `umsch_mm_4_0_api_def.h`; this chunk only exposes register field positions.
- Field encoding meanings for multi-bit values such as VMID, cache policy, bypass mode, priority, redo latency, swap mode, and aperture mode are not documented in this slice.
- Similar macro names exist in sibling VCN generation headers, but field placement differs across generations, especially for JPEG clock-gating layouts.

## Risks and Edge Cases

- The chunk starts mid-register. Treating line 7206 as the beginning of `JPEG_MEMCHECK_SYS_INT_ACK2` would miss the corresponding shift definitions and earlier read-error masks from the previous chunk.
- This is generated hardware-description data. Manual edits to masks or shifts can silently corrupt MMIO programming.
- Some constants use high bits such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`; downstream code should use unsigned 32-bit register values and avoid signedness-sensitive arithmetic.
- Multi-bit fields are not self-validating. Callers must mask or range-check values before shifting into fields such as `INT_OVERRUN`, `IH_USER_DATA`, `REDO_LATENCY`, `MesThreadBusy`, `CACHE_POLICY`, `VMID`, and BAR/aperture fields.
- Repeated aperture groups and mailbox/register pairs are easy to misindex. `VCN_MES_DC_APERTURE0` through `15` all share the same base/mask/control shape, and `UVD_LMI_MMSCH_NC0` through `7` are low/high BAR pairs with a packed VMID register.
- Alias-style registers share field names and likely offsets through the companion offset header, for example `VCN_MES_INTR_ROUTINE_START`/`VCN_MES_MTVEC_LO`, `VCN_MES_IC_BASE_LO`/`VCN_MES_MIBASE_LO`, and `VCN_MES_DC_BASE_LO`/`VCN_MES_MDBASE_LO`. Deduplicating names would break source compatibility.
- `VCN_MES_DC_OP_CNTL` includes both `DEPRECATED` and misspelled `DEPRACATED` field names; this appears to be generated ABI surface and should not be normalized without auditing users.
- The final `#endif` belongs to the whole header, not to an address block in this chunk. Any automated merge/report logic should preserve that file-boundary meaning.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `JPEG_MEMCHECK_SYS_INT_ACK2`, including all `__SHIFT` definitions and read-error masks, is before line 7206.
- Earlier chunks in the same file contain the primary VCN/UVD/SUVD register fields that contextualize the scheduler, memory, and JPEG blocks in this final chunk.
- Companion offset header: every mask/shift macro here needs a matching `reg...` offset and `_BASE_IDX` definition from `vcn_5_3_0_offset.h` to be usable for MMIO access.
- Driver code outside this chunk determines actual sequencing for UMSCH/MES boot, firmware mailbox use, cache invalidation, interrupt routing, aperture setup, and LMI clean/error polling.
- Hardware documentation or generator source is needed to resolve the exact meaning of encoded values and status bits that are named but not enumerated here.

