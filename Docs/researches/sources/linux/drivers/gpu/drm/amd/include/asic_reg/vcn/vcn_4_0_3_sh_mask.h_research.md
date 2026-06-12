# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_82cfa0ac1ef5_0001: lines 1-2276
- chunk_031bc3be8f07_0002: lines 2277-4738
- chunk_8b31ab074293_0003: lines 4739-7122
- chunk_6c2d78ed8e4c_0004: lines 7123-9718
- chunk_970f9ec53246_0005: lines 9719-10919

## Synthesized Findings

### chunk_82cfa0ac1ef5_0001 lines 1-2276

# Chunk Research: chunk_82cfa0ac1ef5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 1-2276

## Scope

This chunk is the opening slice of the generated AMD VCN 4.0.3 shift/mask header. It starts with the AMD MIT-style license, opens the `_vcn_4_0_3_SH_MASK_HEADER` include guard, identifies the `aid_uvd0_uvddec` address block, and defines bitfield constants for VCN/UVD clock-gating and top-control registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible register families are `UVD_TOP_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_CTRL`, many repeated `*_SUVD_CGC_GATE` and `*_SUVD_CGC_GATE2` register maps, and the beginning of repeated `*_SUVD_CGC_CTRL` register maps. The chunk ends at line 2276 immediately after `SCM_SUVD_CGC_CTRL__SRE_MODE__SHIFT`, so the `SCM_SUVD_CGC_CTRL` block is incomplete in this chunk.

## APIs And Data Defined

- The public API surface is a generated macro set named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The range contains 2,200 visible `#define` lines: 1,100 `__SHIFT` macros, 1,099 `_MASK` macros, and the include-guard definition. The shift/mask imbalance is caused by the chunk ending at the first shift macro of `SCM_SUVD_CGC_CTRL`.
- `UVD_TOP_CTRL` exposes `STANDARD` and `STD_VERSION` fields.
- `UVD_CGC_GATE` exposes first-level UVD clock-gate bits for `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_MC`, `LMI_UMC`, `IDCT`, `MPRD`, `MPC`, `LBSI`, `LRBBM`, `UDEC_RE`, `UDEC_CM`, `UDEC_IT`, `UDEC_DB`, `UDEC_MP`, `WCB`, `VCPU`, `MMSCH`, `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, and `PPU`.
- `UVD_CGC_CTRL` exposes dynamic clock control fields, delay timers, and per-block clock-gating mode bits such as `SYS_MODE`, `UDEC_MODE`, `MPEG2_MODE`, `REGS_MODE`, `RBC_MODE`, `LMI_*_MODE`, `WCB_MODE`, `VCPU_MODE`, and `MMSCH_MODE`.
- The first `*_SUVD_CGC_GATE` pattern maps a full 32-bit gate register with fields for video subblocks and codecs: `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264/HEVC/VP9/AV1 variants, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `FBC_PCLK`, `FBC_CCLK`, and `SMPA`.
- That 32-bit `*_SUVD_CGC_GATE` pattern is repeated for many register prefixes visible in this chunk: `AVM`, `CDEFE`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`.
- The `*_SUVD_CGC_GATE2` pattern provides a second gate register for newer or auxiliary units: `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, `SIT_NXT_CMN`, `SIT_NXT_DEC`, and `SIT_NXT_ENC`. `UVD_MPBE0_SUVD_CGC_GATE2` and `UVD_MPBE1_SUVD_CGC_GATE2` visibly stop at `CDEFE`, unlike most other prefixes in this range.
- The `*_SUVD_CGC_CTRL` pattern maps software/dynamic mode control fields for similar subblocks: `SRE_MODE`, `SIT_MODE`, `SMP_MODE`, `SCM_MODE`, `SDB_MODE`, `SCLR_MODE`, `UVD_SC_MODE`, `ENT_MODE`, `IME_MODE`, `SITE_MODE`, `EFC_MODE`, `SAOE_MODE`, `SMPA_MODE`, `MPBE0_MODE`, `MPBE1_MODE`, `SIT_AV1_MODE`, `SDB_AV1_MODE`, `MPC1_MODE`, `AVM_0_MODE`, `AVM_1_MODE`, `SIT_NXT_*_MODE`, `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence execution only when included by driver code that reads, masks, shifts, and writes VCN/JPEG MMIO registers.

The typical consuming flow is:

1. VCN 4.0.3 code includes `vcn_4_0_3_offset.h` for register addresses and this `vcn_4_0_3_sh_mask.h` header for bit fields.
2. Driver code reads a register with helpers such as `RREG32_SOC15(...)`.
3. The code sets or clears fields with constants from this header, for example `UVD_CGC_CTRL__CLK_GATE_DLY_TIMER__SHIFT`, `UVD_CGC_CTRL__MMSCH_MODE_MASK`, or `UVD_SUVD_CGC_GATE__SRE_MASK`.
4. The updated value is written back with helpers such as `WREG32_SOC15(...)` or staged through MMSCH indirect write helpers.

This chunk therefore controls clock-gating behavior indirectly: the numeric bit positions and masks determine which VCN/SUVD hardware blocks are gated, ungated, or placed in software/dynamic mode during initialization, power management, suspend/resume, and SR-IOV setup paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to manipulate hardware register state.
- Visible fields affect VCN top identification/version state, UVD clock-gate enables, clock-gate delay timers, and SUVD sub-block clock-gating mode.
- Hardware state affected by consumers includes decode/encode subblocks such as UDEC, MPEG2, RBC, LMI, MPC, VCPU, MMSCH, SRE/SIT/SMP/SCM/SDB, AV1/VP9/H.264/HEVC-specific units, MPBE instances, AVM instances, CDEFE, EFC, SAOE, and FBC clocks.
- The repeated maps imply a regular hardware schema across several SUVD register instances. Consumers can write similar bit patterns to multiple registers, but correctness still depends on each prefix naming the intended register address from the matching offset header.

## Dependencies

- Direct consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c`; both include `vcn/vcn_4_0_3_offset.h` and `vcn/vcn_4_0_3_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_offset.h`, supplies the `reg...`/address constants for the registers whose fields are defined here.
- Register access depends on SOC15 AMDGPU helper macros and functions such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_WAIT_ON_RREG`, `SOC15_REG_OFFSET`, and MMSCH indirect write paths.
- `vcn_v4_0_3.c` visibly uses this chunk's `UVD_CGC_CTRL`, `UVD_CGC_GATE`, `UVD_SUVD_CGC_GATE`, and `UVD_SUVD_CGC_CTRL` field macros in clock-gating setup and control paths.
- Nearby generated VCN mask headers for other IP revisions define similar names, but this file is the VCN 4.0.3-specific hardware contract and should not be freely substituted with another revision.

## Risks And Invariants

- The main invariant is exact hardware-register-map fidelity. A one-bit error in a `__SHIFT` or `_MASK` macro can gate the wrong block, leave a block powered unexpectedly, or break power-management sequencing.
- Shift and mask pairs must stay synchronized. For a single-bit field, the mask should match `1 << shift`; for multi-bit fields, the mask width must match the hardware field.
- Token-pasting and direct macro users require exact macro spelling. Renaming a field or changing a prefix can break compilation even when the numeric value is unchanged.
- The repeated `*_SUVD_CGC_GATE`, `*_SUVD_CGC_GATE2`, and `*_SUVD_CGC_CTRL` blocks look mechanically identical, but there are visible exceptions such as the shorter `UVD_MPBE0/1_SUVD_CGC_GATE2` maps. Bulk edits or generated-regeneration checks must preserve those exceptions.
- These definitions are shared by normal MMIO programming and MMSCH/SR-IOV-style programming paths. A bad mask can affect both bare-metal and virtualized initialization paths.
- Chunk-local validation will report `SCM_SUVD_CGC_CTRL__SRE_MODE__SHIFT` as unmatched because the rest of that register block starts after line 2276.
- The include guard opens in this chunk and closes later in the file, so this range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `SCM_SUVD_CGC_CTRL` is outside this range; its remaining shift macros, mask macros, and any following `*_SUVD_CGC_CTRL` blocks must be read from the next chunk.
- Later chunks are needed to see the rest of the generated VCN 4.0.3 field map, including non-clock-gating registers and the closing `#endif`.
- This chunk defines bit positions but not register addresses; address resolution depends on `vcn_4_0_3_offset.h`.
- The actual runtime sequencing for enabling/disabling clock gates is outside this header, primarily in `vcn_v4_0_3.c`, `jpeg_v4_0_3.c`, and shared AMDGPU SOC15/MMIO helpers.
- The generator or hardware register database that produced the repeated maps is not visible here, so the authoritative rationale for field omissions, reserved bit gaps, and prefix-specific differences remains external.


### chunk_031bc3be8f07_0002 lines 2277-4738

# Chunk Research: chunk_031bc3be8f07_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 2277-4738

## Scope

This chunk is a middle slice of the generated AMD VCN 4.0.3 shift/mask header. It contains C preprocessor definitions for register bitfield shifts and masks, not executable C code. The range starts inside the `SCM_SUVD_CGC_CTRL` field group and ends inside `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`.

The visible content covers VCN/UVD decode-side register fields for secondary UVD clock-gating control, general-purpose VCPU/system command mailboxes, interrupt enable/status/ack routing, ring-buffer programming, decode context registers, MPEG/MPC setup, ring-buffer controller and semaphore controls, VCPU cache window programming, and the start of LMI/ADP VMID and arbitration fields.

## APIs And Data Defined

- The API surface is a set of public `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- There are 2,156 `#define` lines in this requested range.
- Shift macros encode bit positions, while mask macros encode the corresponding register bit or bit range. Consumers use these with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_P`, and direct bit operations.
- The chunk contains no include guards, typedefs, structs, functions, enums, or inline helpers.

Major visible register families include:

- SUVD clock-gating control fields for `SCM_SUVD_CGC_CTRL`, `SDB_SUVD_CGC_CTRL`, `SIT0_NXT_SUVD_CGC_CTRL`, `SIT1_NXT_SUVD_CGC_CTRL`, `SIT2_NXT_SUVD_CGC_CTRL`, `SIT_SUVD_CGC_CTRL`, `SMPA_SUVD_CGC_CTRL`, `SMP_SUVD_CGC_CTRL`, `SRE_SUVD_CGC_CTRL`, `UVD_MPBE0_SUVD_CGC_CTRL`, `UVD_MPBE1_SUVD_CGC_CTRL`, and `UVD_SUVD_CGC_CTRL`. These repeat a common mode-bit layout for decode/encode sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, AV1/NXT paths, FBC clocks, and `CDEFE`.
- VCPU and system mailbox/interrupt fields: `UVD_GPCOM_*`, `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_STATUS`, `UVD_VCPU_INT_ACK`, `UVD_VCPU_INT_ROUTE`, firmware-driver message fields, `UVD_SUVD_INT_*`, encoder VCPU interrupt fields, `UVD_MASTINT_EN`, and `UVD_SYS_INT_*`.
- Ring and context configuration fields: `UVD_JOB_DONE`, `UVD_CBUF_ID`, `UVD_CONTEXT_ID*`, `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_RB_ARB_CTRL`, `UVD_CTX_*`, and CXW write/interrupt ID fields.
- Decode/MPC setup fields: MPEG2 error/control, frame base/pitch/width/height/picture-count fields, MPRD initial coordinates, DXVA buffer sizing, scratch registers, clock-switch handshake, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`, `UVD_CNTL`, soft-reset fields, WIG control, CGC status groups, and MPC mux/ALU/perf/index/data registers.
- VCPU cache and non-cache aperture fields in address block `aid_uvd0_ecpudec`: cache offsets/sizes 0-8, non-cache offsets/sizes, `UVD_VCPU_CNTL`, PRID/trace/indirect-index fields.
- RBC/semaphore fields in address block `aid_uvd0_uvd_rbcdec`: IB size/update, ring control, VCPU access, firmware semaphore control, read urgency, write-pointer polling, semaphore command/address/timeout controls, engine control, job start, buffer status, and swap control.
- LMI/ADP address-window fields in address block `aid_uvd0_lmi_adpdec`: many 64-bit BAR low/high registers for RE/IT/MP/CM/DB/DBW/IDCT/MPRD/MPC/RBC/LBSI/VCPU/MIF/BSP/BSD/SCLR/image-paste/privacy clients, plus `UVD_ADP_ATOMIC_CONFIG`, `UVD_LMI_ARB_CTRL2`, and the visible start of `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly by controlling which bits AMDGPU driver code reads, sets, clears, acknowledges, or polls during VCN bring-up, clock gating, interrupt handling, firmware startup, and ring-buffer operation.

Typical consuming flow:

1. `vcn_v4_0_3.c` includes `vcn/vcn_4_0_3_offset.h` and this shift/mask header.
2. Driver code computes register addresses with `regUVD_*` offset macros and `SOC15_REG_OFFSET` or related VCN access helpers.
3. Field macros from this chunk are used to compose or inspect register values, for example clock-gating mode masks, VCPU control bits, master interrupt enables, MPC mux fields, ring-buffer controls, or LMI BAR/VMID fields.
4. Values are written through MMIO helpers or MMSCH command-table helpers, causing hardware-visible VCN state changes.

This means any incorrect mask or shift can redirect a field update within the same 32-bit register even though the C control-flow structure remains unchanged.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register bit layout for VCN 4.0.3. Consumer writes affect clock-gated sub-block state, interrupt enable/status/ack bits, firmware and driver mailbox data, ring-buffer base/size/pointer behavior, decode context IDs, soft-reset state, VCPU cache mappings, semaphore behavior, MPC configuration, and LMI memory apertures.
- Many full-width address/data fields use `0xFFFFFFFFL` masks with shift `0x0`; these are halves of 64-bit GPU addresses or unstructured data registers.
- Multi-field registers use packed masks whose shifts must align exactly. Examples include interrupt source groups, cache VMID nibbles, `UVD_RB_ARB_CTRL`, `UVD_MPC_SET_MUX*`, `UVD_VCPU_CNTL`, `UVD_SOFT_RESET`, `UVD_ENC_PIPE_BUSY`, and `UVD_LMI_ARB_CTRL2`.
- Several register groups are deliberately repeated with identical or near-identical layouts across sub-block-specific names, especially SUVD CGC control and interrupt status/ack/enable groups.

## Dependencies

- Direct local consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c`, both of which include this header and the matching offset header.
- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_offset.h`; this chunk only supplies bitfields, not register offsets.
- Register access depends on AMDGPU SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, `SOC15_REG_OFFSET`, DPG-mode write helpers, and MMSCH direct-write/direct-read-modify-write command builders.
- Field manipulation depends on macro naming conventions used by `REG_SET_FIELD` and `REG_GET_FIELD`: the register token and field token are pasted into `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Semantic correctness depends on the generated VCN 4.0.3 hardware register database. The header exposes no validation logic.

## Risks And Invariants

- Exact bit layout is the core invariant. A one-bit shift or mask error can enable the wrong interrupt, acknowledge the wrong status, reset the wrong block, corrupt a ring-buffer control value, or misprogram a GPU address aperture.
- Macro names are part of the compile-time API. Renaming `UVD_RBC_RB_CNTL__RB_NO_FETCH_MASK`, for example, would break token-pasting consumers even if the numeric value remained correct.
- Repeated SUVD CGC groups should remain layout-compatible where they mirror the same hardware field set. Copy/paste or generator drift in one repeated group would be easy to miss because the file is data-heavy.
- Interrupt `*_EN`, `*_STATUS`, and `*_ACK` groups often share source names but not always identical placement across system, VCPU, SUVD, and encoder paths; consumers must not assume unrelated groups have interchangeable masks.
- Full-width BAR low/high fields must stay paired with their offset macros and programming order in driver code. Incorrect low/high pairing can silently point firmware, ring, or codec clients at the wrong memory.
- `0xFFFFFFFFL` masks and high-bit masks rely on unsigned-style use in 32-bit register operations. Consumers should avoid signed arithmetic assumptions around these constants.
- The requested range begins and ends mid-group. Chunk-local tools must not treat the missing preceding `//SCM_SUVD_CGC_CTRL` line or following `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` mask lines as file-level errors.

## Unresolved Cross-Chunk References

- Lines immediately before this range contain the `//SCM_SUVD_CGC_CTRL` anchor and the prior `SAOE_SUVD_CGC_CTRL` group. This chunk starts at the first visible `SCM_SUVD_CGC_CTRL` define, not at its comment anchor.
- Lines immediately after this range complete `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` with masks for cache VMIDs 4-8 and continue into `UVD_LMI_VCPU_NC_VMIDS_MULTI`.
- The first chunk of this file contains the opening license/include guard and earlier VCN/JPEG/SUVD mask groups needed for a full per-file inventory.
- Later chunks contain additional LMI, VMID, memory-controller, JPEG, RAS, and memcheck field groups plus the closing include guard.
- Field semantics such as reset polarity, write-one-to-clear behavior, and legal encoded values are not derivable from these masks alone; they require hardware documentation or the driver code paths that use each field.


### chunk_8b31ab074293_0003 lines 4739-7122

# Chunk Research: chunk_8b31ab074293_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 4739-7122

## Scope

This chunk is a generated-style AMD VCN 4.0.3 register field header segment. It contains only preprocessor constants: 2,171 `#define` entries plus register/address-block comments. There are no functions, types, or executable statements in the range.

The chunk starts in the middle of `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` mask definitions, then covers LMI control/status/performance fields, VCN RAS control, JPEG decoder registers, JPEG SCLK/output/tiling registers, EDCC error-status banks, JRBC command ring fields, JMI/LMI JPEG memory-interface controls, common JPEG/JMI interrupt and memory-check registers, JPEG clock/memory clock-gating registers, JPEG perf-bank counters, and the beginning of UVD power-gating FSM fields. It ends inside `UVD_PGFSM_STATUS`, after status shifts and before the remaining status masks.

Visible address blocks include:

- Existing LMI block continuing from the previous chunk.
- `aid_uvd0_uvd_jpeg0_jpegnpdec`.
- `aid_uvd0_uvd_jpeg_sclk0_jpegnpsclkdec`.
- `aid_uvd0_vcn_edcc_dec`.
- `aid_uvd0_uvd_jrbc0_uvd_jrbc_dec`.
- `aid_uvd0_uvd_jmi0_uvd_jmi_dec`.
- `aid_uvd0_uvd_jmi_common_dec`.
- `aid_uvd0_uvd_jpeg_common_dec`.
- `aid_uvd0_uvd_jpeg_common_sclk_dec`.
- `aid_uvd0_uvd_pg_dec`.

## APIs And Data Surface

The "API" provided by this chunk is the macro namespace consumed by AMDGPU/VCN driver code when composing or decoding memory-mapped register values. Every register field generally has a `__SHIFT` macro and a corresponding `_MASK` macro, using names of the form:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Important groups exported in this line range include:

- LMI/MC interface fields: `UVD_LMI_VCPU_NC_VMIDS_MULTI`, `UVD_LMI_LAT_CTRL`, `UVD_LMI_LAT_CNTR`, `UVD_LMI_AVG_LAT_CNTR`, `UVD_LMI_SPH`, `UVD_LMI_CTRL2`, `UVD_LMI_URGENT_CTRL`, `UVD_LMI_CTRL`, `UVD_LMI_STATUS`, `UVD_LMI_PERFMON_*`, `UVD_LMI_ADP_SWAP_CNTL`, VMID selectors, MC credits, ADP indirect index/data, ADP page-fault enable, prefetch control, and MIF reference-luma 64-bit BAR fields.
- RAS and JPEG non-power-domain decode fields: `VCN_RAS_CNTL`, `UVD_JPEG_CNTL`, JPEG ring-buffer base/write/read/size, decode count, SPS picture format fields, restart timer, scratch, local JPEG interrupt enable/status fields, tier-control fields, and tier status.
- JPEG SCLK/output fields: `UVD_JPEG_OUTBUF_CNTL`, output write/read pointers, pitch/UV pitch, GFX8/GFX10 tiling surfaces/address config, address mode, output XY, GPCOM command/data registers, scratch, and soft reset.
- EDCC status fields: `VCN_UE_ERR_STATUS_*` for VIDD, VIDV, JPEG0S/JPEG0D through JPEG7S/JPEG7D, and `VCN_CE_ERR_STATUS_*_MMSCHD`.
- JPEG ring-buffer controller fields: `UVD_JRBC0_UVD_JRBC_*` for ring/IB write pointers, control, urgent control, reference data, conditional read timers, soft reset, status, buffer status, preempt command/fence data, ring size, and scratch.
- JPEG memory-interface fields: `UVD_JMI0_UVD_JPEG_DEC_PF_CTRL`, `UVD_JMI0_UVD_LMI_JRBC_CTRL`, `UVD_JMI0_UVD_LMI_JPEG_CTRL`, `UVD_JMI0_JPEG_LMI_DROP`, JRBC/JPEG VMID selectors, preempt fence BARs, JRBC ring/IB BARs, JPEG read/write BARs, swap controls, atomic controls, and atomic user write BARs.
- Common JMI fields: `UVD_JADP_MCIF_URGENT_CTRL`, `UVD_JMI_URGENT_CTRL`, `UVD_JMI_CTRL`, memory-check safe address/clamping, JMI latency/perfmon counters, clean-status bits for LMI and JPEG cores, and `UVD_JMI_CNTL`.
- Common JPEG system interrupt fields: `JPEG_SOFT_RESET_STATUS`, `JPEG_SYS_INT_EN`, `JPEG_SYS_INT_EN1`, `JPEG_SYS_INT_STATUS`, `JPEG_SYS_INT_STATUS1`, `JPEG_SYS_INT_ACK`, and `JPEG_SYS_INT_ACK1`.
- JPEG memory-check interrupt fields: `JPEG_MEMCHECK_SYS_INT_EN`, `JPEG_MEMCHECK_SYS_INT_EN1`, `JPEG_MEMCHECK_SYS_INT_STAT`, `JPEG_MEMCHECK_SYS_INT_STAT1`, `JPEG_MEMCHECK_SYS_INT_STAT2`, `JPEG_MEMCHECK_SYS_INT_ACK`, `JPEG_MEMCHECK_SYS_INT_ACK1`, and `JPEG_MEMCHECK_SYS_INT_ACK2`.
- JPEG common control fields: `JPEG_MASTINT_EN`, `JPEG_IH_CTRL`, `JRBBM_ARB_CTRL`.
- JPEG clock/memory clock gating fields: `JPEG_CGC_GATE`, `JPEG_CGC_CTRL`, `JPEG_CGC_STATUS`, `JPEG_COMN_CGC_MEM_CTRL`, `JPEG_DEC_CGC_MEM_CTRL`, and `JPEG_ENC_CGC_MEM_CTRL`.
- JPEG performance-bank fields: `JPEG_PERF_BANK_CONF`, `JPEG_PERF_BANK_EVENT_SEL`, and `JPEG_PERF_BANK_COUNT0` through `JPEG_PERF_BANK_COUNT3`.
- Power-gating FSM fields: full `UVD_PGFSM_CONFIG` shift/mask definitions and the start of `UVD_PGFSM_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The only behavior is compile-time macro substitution by C preprocessing.

Driver code using these definitions typically follows register programming flows outside this file:

- Read-modify-write flows combine a field value with a `__SHIFT` and `_MASK`, then write the resulting register value to a VCN MMIO register whose address is defined in a companion register-offset header.
- Poll/status flows read a register and isolate fields with `_MASK` and `__SHIFT`.
- Interrupt flows use enable, status, and ack registers with matching bit layouts. This chunk shows this pattern for local JPEG interrupts, common JPEG system interrupts, and JPEG memory-check interrupts.
- Reset and power flows use paired control/status fields. Examples include JPEG soft reset controls/status, JRBC soft reset/status, JMI clean-status bits, clock-gating active/status bits, and `UVD_PGFSM_CONFIG` versus `UVD_PGFSM_STATUS`.
- Error handling flows use EDCC `*_ERR_STATUS_LO_*` and `*_ERR_STATUS_HI_*` pairs: low registers expose valid flags, address, and memory id; high registers expose ECC/parity/other classification, error info, counters, poison or FED fields, reserved bits, and `Err_clr`.

Because these are raw macros, ordering in the file matters only for humans and generated include consistency, not for execution.

## State And Invariants

The state modeled by this chunk is hardware register state, not C variable state. Important hardware state categories include:

- VMID state for LMI VCPU cache/non-cache accesses, RBC ring/IB accesses, JRBC ring/IB accesses, JPEG read/write accesses, atomic writes, and preempt fence writes.
- Memory-interface state for read/write burst limits, arbitration waits, urgency/QoS watermarks, MC/UMC urgent assertion, outstanding read behavior, write-clean timers, coherency enables, page-fault handling, prefetch controls, BAR low/high address halves, and byte/MC swap controls.
- JPEG decode state for request enable, error reset, debug mux, format conversion, VUP mode, timeout handling, ROI crop behavior, ring-buffer pointers, output-buffer pointers, pitch, tiling/address modes, GPCOM command/data, picture dimensions, chroma/output format, sampling factors, tables, restart interval, and decode counters.
- Interrupt state for local JPEG events/errors, common system interrupt enables/status/ack, memory-check interrupt enables/status/ack, master interrupt enable, interrupt handler routing/control, and RAS control readiness/rearm.
- EDCC/RAS state for uncorrectable and correctable error reporting across VIDD, VIDV, MMSCHD, and per-JPEG SRAM/data banks.
- Clean/reset/power/clock state for LMI/JMI clean signals, JPEG/JRBC/JMCIF soft reset status, JPEG decode/encode/common clock-gating gates/status, memory low-power controls, and PGFSM power config/status per UVD sub-block.

Key invariants visible from field layout:

- Most registers are 32-bit fields, reflected by masks ending in `L` and many full-register masks of `0xFFFFFFFFL`.
- VMID fields are usually 4-bit nibbles; multiple VMIDs are packed at 4-bit boundaries.
- 64-bit addresses are split into low `BITS_31_0` and high `BITS_63_32` registers, both full-width masks.
- Common interrupt enable/status/ack groups intentionally mirror each other. Code that changes one set must preserve bit-position symmetry across `*_EN`, `*_STATUS` or `*_STAT`, and `*_ACK` registers.
- Decode-core fields are repeatedly indexed for JPEG0 through JPEG7. The bit placement is mostly linear and packed, so off-by-one copy/paste errors are a high risk when regenerating or editing manually.
- EDCC status low/high pairs repeat a common schema. Low status masks cover valid flags, address, and memory id. High status masks cover error type/details/counters and clear bits. Correctable MMSCHD status uses `CE_Cnt`, `Other`, and `Poison`, while uncorrectable banks use `UE_Cnt`, `Parity`, and `FED_Cnt`.
- Clock-gating status bits pair VCLK/SCLK active status per JPEG decoder instance and for JPEG encode/JMCIF/JRBBM domains.
- `UVD_PGFSM_CONFIG` uses 2-bit fields for each UVD sub-block power config from bit 0 through bit 29; `UVD_PGFSM_STATUS` begins with the same 2-bit packing pattern.

## Dependencies

This header depends on companion AMD ASIC register headers that provide the actual register offsets and any higher-level helper macros. By itself, this chunk only names field positions and masks. The likely neighboring dependencies are:

- The same `vcn_4_0_3_sh_mask.h` chunks before and after this range for complete register definitions split by oversized-file chunking.
- Companion VCN 4.0.3 offset headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/`, commonly used together with `*_sh_mask.h` headers.
- AMDGPU register access helpers outside this file, such as code that performs `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, or generated register-index lookups.
- VCN/JPEG driver code that uses these macros to initialize rings, program JPEG decode/output surfaces, handle interrupts, set up VMIDs/BARs, manage reset/clock/power gates, and read/clear RAS or memory-check status.
- Hardware register specification generation tooling. The consistent names, fixed-width masks, and address-block comments indicate that this file is generated or maintained from AMD register databases rather than hand-authored driver logic.

No local includes, C declarations, or helper definitions appear in this chunk.

## Risks

The primary risk is semantic drift between these constants and the hardware specification. Since consumers treat these macros as authoritative field encodings, a wrong shift or mask can silently program the wrong hardware bits.

Boundary risk exists at both ends of the requested range. The first lines are only the tail of `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`, and the final lines are only the first part of `UVD_PGFSM_STATUS`. Any per-register analysis or automated completeness check must merge with adjacent chunks before declaring those two registers complete.

Interrupt register symmetry is fragile. `JPEG_SYS_INT_EN`, `JPEG_SYS_INT_STATUS`, and `JPEG_SYS_INT_ACK` share many bit positions, as do memory-check `EN`, `STAT`, and `ACK` registers. If a later change updates one group without matching the others, interrupt masking or clearing could break.

Indexed JPEG0-JPEG7 fields create copy/paste and generation risks. This chunk has repeated decode-core, JRBC, output-buffer, memcheck, EDCC, clock-gating, and reset fields for eight JPEG decoder lanes; one shifted index or skipped bit would affect only one lane and may be hard to detect without hardware tests.

Full-register and split-address fields can be misused by consumers. BAR low/high pairs need coherent 64-bit programming order and correct VMID/swap settings; using only one half or mixing endian/swap fields can direct hardware DMA to the wrong address.

EDCC clear bits are high-impact. `Err_clr` fields share the high bit in many high-status registers; code that writes an entire decoded status value back instead of an explicit clear mask can accidentally clear or preserve stale error state incorrectly.

Reserved masks are exposed for several EDCC high registers. Driver code should avoid writing reserved bits unless the hardware programming guide explicitly requires a preserved read-modify-write pattern.

Power/clock/reset fields affect block availability. Incorrect `JPEG_CGC_*`, `JPEG_*_CGC_MEM_CTRL`, `JPEG_SOFT_RESET_STATUS`, `UVD_JMI_CNTL`, or `UVD_PGFSM_*` usage can leave JPEG, JRBC, JMCIF, or UVD sub-blocks gated or reset while software expects them to service rings and interrupts.

## Unresolved Cross-Chunk References

- Lines before 4739 contain the `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` comment and the missing shift definitions for earlier VCPU cache VMID fields. This chunk starts with only the tail masks for that register.
- The previous chunk likely contains earlier LMI register families and the address-block context for the initial LMI section.
- Lines after 7122 contain the rest of `UVD_PGFSM_STATUS` masks and any following power-gating or later VCN register definitions. This chunk cannot fully document `UVD_PGFSM_STATUS` alone.
- Actual register offsets are not present in this `*_sh_mask.h` file. Consumers must pair these field macros with companion offset headers to know MMIO addresses.
- Higher-level driver flows that consume these macros are outside this chunk, so exact call sites for JPEG ring setup, interrupt handling, RAS processing, clock gating, and power gating remain cross-file references.


### chunk_6c2d78ed8e4c_0004 lines 7123-9718

# Chunk Research: chunk_6c2d78ed8e4c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`  
Line range: 7123-9718

## Scope

This chunk is a generated AMD VCN 4.0.3 register shift/mask header section. It contains C preprocessor `#define` constants for hardware register bit positions and masks, plus generated register/address-block comments. It has no functions, structs, enums, executable statements, or software-owned storage.

The slice starts inside the tail of `UVD_PGFSM_STATUS`, covers VCN/UVD power, DPG, scratch/status, page-fault, RAS, doorbell, ring-buffer, MMSCH, S/LMI, JRBC instance, and JMI instance bitfield definitions, and ends immediately after the first register of the `aid_uvd0_uvd_jmi5_uvd_jmi_dec` address block.

## APIs And Data Surface

The exported API surface is macro-only. Consumers combine these macros with companion register-address macros from nearby generated ASIC headers to build register values, extract fields from MMIO reads, and perform register read-modify-write operations.

Major visible macro groups:

- Power and gating state: trailing `UVD_PGFSM_STATUS` fields, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_PG_IND_INDEX/DATA`, `UVD_DPG_LMA_*`, `UVD_DPG_PAUSE`, VCPU cache BAR/offset/VMID fields, `UVD_DPG_CLK_EN_VCPU_REPORT`, and clock deep-sleep controls for `UVD_VCLK_DS_CNTL` and `UVD_DCLK_DS_CNTL`.
- Memory space and cache windows: JPEG decoder/encoder read/write space masks, MMSCH non-cache spaces, UVD atomic space, S/LMI MMSCH NC0-NC7 64-bit BAR low/high definitions, MMSCH LMI control/status, and LMI/JMI address BAR fields.
- Security, filtering, firmware, error, and RAS state: `CC_UVD_HARVESTING`, `UVD_REG_FILTER_EN`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_FW_VERSION`, `UVD_PF_STATUS`, VCPU error-detect ranges and error address fields, `UVD_GPUIOV_STATUS`, VCPU/VCODEC and JPEG RAS status, MMSCH fatal/RAS controls, and PMI arbitration RAS controls.
- Scratch, counters, version, and feature capability: `UVD_SCRATCH1` through `UVD_SCRATCH15`, `UVD_SCRATCH32`, `UVD_FREE_COUNTER_REG`, `UVD_TSC_LOWER/UPPER`, `VCN_FEATURES`, `UVD_VERSION`, and `UVD_GFX8/GFX10_ADDR_CONFIG`.
- Ring and doorbell controls: `VCN_JPEG_DB_CTRL1` through `VCN_JPEG_DB_CTRL7`, `VCN_JPEG_DB_CTRL`, `VCN_RB_DB_CTRL`, `VCN_RB1_DB_CTRL` through `VCN_RB4_DB_CTRL`, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, and read/write pointer fields for UVD, output, audio, and RBC rings.
- MMSCH scheduler and virtualization: ucode/SRAM address-data registers, VF SRAM/DB/context offsets, control and interrupt registers, VF VMID/context/GPCOM/mailbox fields, non-cache windows, processor state, last memory access reporting, scratch fields, GPU IOV scheduling blocks 0-2, command control/status, active function IDs, VM busy status, VFID FIFOs, NACK status, mailbox data, and IP-specific scheduling/status variants.
- JRBC decode command rings: repeated `UVD_JRBC1` through `UVD_JRBC7` blocks define ring write/read pointers, ring control, indirect buffer size, urgent control, conditional read timers, soft reset, status bits, ring/IB buffer status, preempt commands and fence data, ring size, and scratch fields.
- JMI decode memory interfaces: repeated `UVD_JMI1` through `UVD_JMI4` blocks define JPEG decoder page-fault control, JRBC/JPEG LMI controls, drop bits, JRBC IB/RB/JPEG/preempt VMIDs, 64-bit BAR low/high pairs for preempt fences, ring buffers, memory writes, JPEG read/write, indirect buffers, byte-swap controls, and atomic write controls. The chunk also includes the opening `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL` register.

## Control Flow

There is no runtime control flow in this header slice. The order is register-layout order, with each register comment followed by paired `__SHIFT` and `_MASK` macros for its fields.

The implied downstream access pattern is conventional generated-register usage:

- To write a field, driver code clears the field mask, shifts the new value by the `__SHIFT`, applies the `_MASK`, and writes the result through MMIO helpers.
- To read a field, driver code masks the register value and shifts it back by the matching `__SHIFT`.
- For low/high BAR pairs, downstream code must split or combine 64-bit GPU addresses using the low `BITS_31_0` and high `BITS_63_32` register fields.
- For repeated hardware instances, control flow is external to this file. The header encodes instances by macro prefix, such as `UVD_JRBC1` through `UVD_JRBC7` and `UVD_JMI1` through `UVD_JMI5`, rather than providing loops or tables.
- Indexed access is implied by pairs such as `UVD_PG_IND_INDEX/DATA`, MMSCH ucode/SRAM address-data registers, and DPG LMA control/data/mask registers, but sequencing and polling rules are not included here.

## State

This chunk does not create software state. It describes VCN/UVD hardware register state.

Visible state categories include:

- Power-management state for UVD and JPEG blocks, including power status, power-gating mode, clock-gating mode, snoop-disable bits, DPG pause request/ack bits, and stall controls.
- Memory-interface state for JPEG, MMSCH, JRBC, JMI, VCPU cache, atomics, VMID selection, BAR base addresses, read/write burst behavior, endian/byte-swap configuration, and drop/clamping/urgency behavior.
- Firmware and diagnostics state, including firmware version, free counters, timestamp counters, scratch registers, VCPU error windows, instruction error addresses, page-fault occurrence/clear bits, and security register violation reports.
- RAS and virtualization state for GPUIOV, VF contexts, command scheduling, active functions, VM busy bits, VFID FIFO state, MMSCH mailbox traffic, and fatal/error status reporting.
- Ring-buffer state for the main UVD rings, output/audio/RBC rings, JPEG doorbells, per-ring enablement, write-pointer controls, JRBC ring pointers, indirect buffers, preemption commands, preempt fence data, and buffer status flags.
- Feature and version state exposed through `VCN_FEATURES` and `UVD_VERSION`, including codec-feature capability bits and hardware revision metadata fields.

## Dependencies

This chunk depends on the rest of `vcn_4_0_3_sh_mask.h` for complete bitfield coverage. The first visible lines are not the start of `UVD_PGFSM_STATUS`, and the last visible block is only the beginning of the `UVD_JMI5` register group.

Consumers also need the companion generated register-offset header for VCN 4.0.3 to locate the MMIO registers represented by these masks. The macros here only describe field positions and masks; they do not expose register addresses, reset values, legal enumerations, access permissions, or read/write side effects.

Likely users are AMDGPU VCN, JPEG, MMSCH, power-management, virtualization, and reset/error paths under `drivers/gpu/drm/amd/`. Those users typically include generated `asic_reg` headers and higher-level register helper macros that bind register addresses to these mask/shift definitions.

Hardware-level dependencies visible in the names include VCN/UVD DPG and clock/power-gating rules, GPU virtual memory VMID assignment, MMSCH scheduler protocol, GPU IOV VF scheduling/mailbox protocol, JRBC ring and indirect-buffer programming, JPEG decode preemption, RAS/page-fault handling, and JMI/LMI memory transaction behavior.

## Risks

- Mask/shift accuracy is critical. A one-bit error can alter adjacent hardware fields, especially in dense status/control registers such as `UVD_PF_STATUS`, `VCN_FEATURES`, `MMSCH_CNTL`, `MMSCH_GPUIOV_CMD_CONTROL_*`, `UVD_JRBC*_UVD_JRBC_STATUS`, and JMI swap/atomic controls.
- Some fields are status, some are controls, and some appear to be clear bits. This header does not encode access semantics such as write-one-to-clear, read-only, sticky, or self-clearing behavior, so downstream code must follow the hardware spec and existing driver sequences.
- The repeated JRBC and JMI instance blocks are mechanically similar but instance-specific. Copying a mask from the wrong prefix, or updating one instance without the matching peers, can misprogram only a subset of JPEG decode rings or memory interfaces.
- Low/high 64-bit BAR definitions can be misordered or updated non-atomically by consumers. Incorrect address splitting affects firmware cache windows, MMSCH non-cache apertures, preempt fences, JRBC ring buffers, JPEG read/write buffers, and IB memory write targets.
- VMID and VF/GPU IOV fields are security-sensitive. Incorrect masks or shifts may route memory transactions, command scheduling, or mailbox state to the wrong virtual function or address space.
- Several generated field names include spelling as emitted by hardware headers, such as `OCCURED`. Consumers and research tooling should preserve those spellings instead of normalizing them.

## Unresolved Cross-Chunk References

- Lines before 7123 contain the beginning of `UVD_PGFSM_STATUS`, including the earlier shift definitions for the power-status fields whose masks are visible in this chunk.
- Lines after 9718 contain the remainder of `aid_uvd0_uvd_jmi5_uvd_jmi_dec`, likely mirroring the full JMI decode register pattern shown for `UVD_JMI1` through `UVD_JMI4`.
- Companion VCN 4.0.3 register address headers are outside this chunk, so exact MMIO offsets and instance base addresses cannot be resolved here.
- Driver call sites are outside this header, so this chunk alone cannot determine which masks are actively used, which fields are generated but unused, or which programming sequences require polling, ordering, locks, reset waits, or firmware coordination.
- Enumerated values and reset defaults are not present. The masks reveal bit widths, but not legal values for power states, swap modes, ring status encodings, error codes, VMID ownership, RAS policy fields, or feature capability interpretation.


### chunk_970f9ec53246_0005 lines 9719-10919

# Chunk Research: chunk_970f9ec53246_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 9719-10919

## Scope

This chunk is the tail portion of a generated AMD VCN 4.0.3 register shift/mask header. It contains C preprocessor constants only: no functions, structs, inline helpers, executable statements, or runtime branches.

The range starts at `UVD_JMI5_UVD_LMI_JRBC_CTRL` and therefore excludes the immediately preceding `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL` field macros for the same `aid_uvd0_uvd_jmi5_uvd_jmi_dec` address block. It then covers complete JMI6 and JMI7 decoder-side register-mask blocks, the `uvdctxind` context-indexed controls, the `lmi_adp_indirect` CRC/swap/memcheck blocks, and the file-closing `#endif`.

Within the requested lines there are 1,064 `#define` macros: 532 `__SHIFT` definitions and 532 `_MASK` definitions. The shift/mask count is balanced for this chunk even though the JMI5 address block is not complete at the start of the range.

## APIs And Register Families

The exported API is a macro namespace for packing and testing VCN register fields. Each visible field is represented by two symbols:

- `<REGISTER>__<FIELD>__SHIFT` for the field's low bit.
- `<REGISTER>__<FIELD>_MASK` for the field's mask.

Major visible families:

- `UVD_JMI5_*`, `UVD_JMI6_*`, and `UVD_JMI7_*` JPEG/JRBC/LMI/JMI decoder-instance fields. These define LMI read/write arbitration enables, maximum burst fields, swap fields, JPEG/JRBC drop controls, VMID selectors, 64-bit BAR low/high halves, preempt fence/BAR/VMID fields, decoder memory-swap controls, atomic write controls, and atomic/JPEG/JRBC memory base selectors. JMI6 and JMI7 include their `UVD_JPEG_DEC_PF_CTRL` page-fault handling and software-gating fields; JMI5's matching PF control block is just before this range.
- `UVD_CGC_*` context-indexed clock/memory gating controls. `UVD_CGC_MEM_CTRL` exposes light-sleep enables for LMI, MPC, MPRD, WCB, UDEC subblocks, SYS, VCPU, MIF, LCM, MMSCH, and MPC1 plus set/clear delay fields. `UVD_CGC_CTRL2` exposes dynamic clock ramp enables and a gater divider field. `UVD_CGC_MEM_DS_CTRL` and `UVD_CGC_MEM_SD_CTRL` expose deep-sleep and shutdown enables for the same memory/subblock families.
- `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`, each a full 32-bit `DATA` field.
- `UVD_IH_SEM_CTRL`, which describes interrupt-handler/semaphore stall enables, clean-status bits, VMID, user-data, and ring-id fields.
- `UVD_LMI_CRC0`, `UVD_LMI_CRC1`, `UVD_LMI_CRC2`, `UVD_LMI_CRC3`, and `UVD_LMI_CRC10` through `UVD_LMI_CRC15`, each exposing a full 32-bit `DATA` field.
- `UVD_LMI_SWAP_CNTL2`, defining SCPU read/write, atomic, CENC, and FBC key memory-controller swap fields.
- `UVD_MEMCHECK_*` interrupt enable/status/ack layouts for system and VCPU reporting. The first-generation memcheck registers cover broad low/high error or ack classes such as RE, IT, MP, DB, DBW, CM, MIF reference/DBW/CM co-location, VCPU, BSP0/BSP1, SRE, IT read, CM read, DB read, MIF read, IDCT, MPC, LBSI, RBC, BSP2/BSP3, SCLR/SCLR2, and PREF.
- `UVD_MEMCHECK2_*` system and VCPU status/ack layouts. These focus on read-side low/high error or ack bits for CM, DB, MIF, IDCT, MPC, LBSI, RBC, BSP2/BSP3, SCLR/SCLR2, and PREF.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Comment lines identify register names or address-block transitions.
2. `__SHIFT` macros list field positions for each register.
3. `_MASK` macros list the corresponding bit masks.
4. Repeated hardware instances are represented by repeated generated macro families for JMI5, JMI6, and JMI7 rather than by C loops or templates.

The ordering still matters for research and merge validation. JMI5 is a continuation from a previous chunk; JMI6 and JMI7 are full repeated blocks; `uvdctxind` and `lmi_adp_indirect` are separate address-block contexts; the final `#endif` closes the header guard started outside this range.

## State

This header owns no mutable runtime state. It contributes compile-time symbolic state to translation units that include the VCN 4.0.3 generated register headers.

Important encoded state includes:

- LMI/JMI memory-transaction behavior for JPEG and JRBC clients: arbitration wait bits, read/write maximum burst sizes, byte/word swap modes, and read/write/atomic drop controls.
- Per-client VMID selectors for JRBC indirect buffers, JRBC ring buffers, JPEG reads/writes, JPEG preempt, and JPEG atomic writes.
- Split 64-bit base-address fields for JPEG preempt fences, JPEG read/write windows, JRBC ring/indirect-buffer windows, memory-write windows, and atomic write windows. Each low/high register exposes a full-width 32-bit half.
- Decoder-side swap policy for ring buffers, indirect buffers, memory read/write paths, preempt writes, JPEG reads/writes, and atomic paths.
- Context-indexed memory power controls for light sleep, deep sleep, shutdown, dynamic clock ramping, and memory-gating delays.
- Scratch and CRC data slots as full 32-bit fields.
- Interrupt/semaphore control state for IH stall behavior, semaphore stall behavior, clean status, VMID, user data, and ring id.
- Memcheck interrupt enable, status, and acknowledgement bit layouts for both system and VCPU destinations, including separate low/high error reporting for many UVD subblocks.

Because these are global preprocessor names, a wrong mask or shift silently changes every call site that packs, clears, or tests the affected VCN register field.

## Dependencies

This chunk depends on context outside the requested lines:

- The include guard, generated-file provenance, top-level register namespace, and earlier VCN mask families are outside this chunk.
- The start of `aid_uvd0_uvd_jmi5_uvd_jmi_dec`, including `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL`, is immediately before line 9719.
- Numeric register offsets are not in this `_sh_mask.h` header. Consumers need the companion VCN 4.0.3 offset headers and AMDGPU register access helpers to combine offsets with these field masks.
- Hardware behavior such as reset values, access types, write-one-to-clear semantics, privilege constraints, clock/power sequencing, and side effects is not encoded here.
- JMI5/JMI6/JMI7 macro repetition assumes external driver logic knows which physical decoder/JMI instance is being programmed and whether the ASIC exposes that instance.
- Memcheck status/ack users need external interrupt and recovery code to interpret whether low/high bits represent address-bound violations, memory protection, or other hardware-documented fault classes.

## Risks And Edge Cases

- The range starts inside the JMI5 address block. JMI5's `UVD_JPEG_DEC_PF_CTRL` shift/mask macros are absent here, while JMI6 and JMI7 include their PF control fields. A merged report should connect this chunk with the previous one before comparing JMI instance coverage.
- JMI5, JMI6, and JMI7 definitions are highly repetitive but instance-prefixed. Manual normalization or copy/paste edits would risk changing the instance number while preserving plausible-looking field names.
- Some same-purpose register families use different bit positions between system and VCPU views. For example, memcheck2 system status places `MIF_BSP2` fields at bits 22-23, while memcheck2 VCPU status places them at bits 18-19. Consumers should not assume identical layouts from similar field names.
- The first-generation memcheck status and ack registers report only some read-side categories in the high bits visible here; enable registers use a different one-bit-per-category layout. Enable masks cannot be reused directly as status or ack masks.
- Full-width `0xFFFFFFFFL` data and BAR-half masks are intentionally broad. Callers still need offset, alignment, and high/low write-order rules from hardware documentation or existing driver sequencing.
- Power-gating and memory-sleep fields affect VCN availability. Incorrect masks in `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, or `UVD_CGC_MEM_SD_CTRL` could gate a required subblock or leave one powered unexpectedly.
- Drop controls and atomic controls can suppress or alter memory transactions. Misprogramming `JPEG_LMI_DROP` or `UVD_JMI_ATOMIC_CNTL` fields could hide faults or break JPEG/JRBC memory traffic.
- The chunk ends with the header's closing `#endif`; there is no next in-file register block after line 10919, but the matching `#ifndef/#define` guard is outside this chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `aid_uvd0_uvd_jmi5_uvd_jmi_dec`, especially `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL`.
- Previous chunks: include guard start, generated-header metadata, earlier VCN/JMI instances, and any register-mask families that conceptually pair with the JMI5-7 blocks.
- Companion generated headers: VCN 4.0.3 register offsets/base indices and any enum/value headers used to provide legal field values for these masks.
- Driver call sites: AMDGPU VCN initialization, ring setup, power-gating, interrupt handling, and memory-check recovery code that actually reads or writes these registers is outside this source chunk.
- Hardware specification: reset values, access permissions, write-clear behavior, sequencing requirements, and ASIC-instance availability cannot be resolved from this mask-only chunk.

