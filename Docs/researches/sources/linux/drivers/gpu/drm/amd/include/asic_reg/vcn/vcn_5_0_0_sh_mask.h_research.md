# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c8a81da5e764_0001: lines 1-2275
- chunk_d1358696924f_0002: lines 2276-4763
- chunk_0418f3c15e27_0003: lines 4764-7374
- chunk_cdb4d9d65121_0004: lines 7375-7666

## Synthesized Findings

### chunk_c8a81da5e764_0001 lines 1-2275

# Chunk Research: chunk_c8a81da5e764_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 1-2275

## Scope

This chunk covers the opening of the generated AMD VCN 5.0.0 register shift/mask header. It contains the MIT-style AMD copyright/license block, the `_vcn_5_0_0_SH_MASK_HEADER` include guard, and the beginning of the `uvd_uvddec` address block.

The functional content is a sequence of C preprocessor constants for UVD/VCN clock-gating and top-control register bitfields. Each register group is introduced by a `//REGISTER_NAME` comment and then provides `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. The chunk ends inside the `SMP_SUVD_CGC_CTRL` group after `SMP_SUVD_CGC_CTRL__SITE_MODE__SHIFT`.

## APIs and Entry Points

This header exposes macro APIs only; it declares no functions, structs, enums, or variables.

The macros are intended to be consumed by AMDGPU/DRM driver code that reads, writes, masks, shifts, or composes register bitfields. Visible macro families include:

- Header guard: `_vcn_5_0_0_SH_MASK_HEADER`.
- Top-level UVD control: `UVD_TOP_CTRL__STANDARD*` and `UVD_TOP_CTRL__STD_VERSION*`.
- Main UVD clock-gating masks and modes: `UVD_CGC_GATE__*` and `UVD_CGC_CTRL__*`.
- SUVD clock-gating register families: `AVM_`, `EFC_`, `ENT_`, `IME_`, `PPU_`, `SAOE_`, `SCM_`, `SDB_`, `SIT0_NXT_`, `SIT1_NXT_`, `SIT2_NXT_`, `SIT_`, `SMPA_`, `SMP_`, `SRE_`, and `UVD_SUVD_CGC_GATE__*`.
- Secondary SUVD gate register families ending in `CGC_GATE2`, covering fields such as `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, and `SIT_NXT_*`.
- SUVD clock-gating control register families ending in `CGC_CTRL`, from `AVM_SUVD_CGC_CTRL` through the start of `SMP_SUVD_CGC_CTRL`.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor expands these constants at compile time.

The implied usage flow is external driver code selecting a register macro prefix, applying a `*_MASK` to isolate or clear a bitfield, and applying the corresponding `*_SHIFT` to pack or unpack the field value. Register comments provide grouping, while the generated names encode the register and field relationship.

The definitions follow three repeated layouts:

- `UVD_TOP_CTRL` has a small two-field layout for standard and version bits.
- `*_CGC_GATE` groups describe per-subblock clock-gate enable bits for codec/VCN blocks and codec-specific blocks such as H.264, HEVC, VP9, AV1, FBC, and SMPA.
- `*_CGC_CTRL` groups describe clock-gating mode bits for the same or related blocks, with gaps for high-bit fields such as `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.

## State

The chunk defines symbolic register state descriptions, not live program state. The hardware state represented by these constants is external MMIO/register state in the VCN/UVD block.

Important state categories represented by the macros include:

- UVD top control fields: `STANDARD` and `STD_VERSION`.
- Main UVD clock-gating fields: `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_*`, `IDCT`, `MPRD`, `MPC`, `LBSI`, `LRBBM`, `UDEC_*`, `WCB`, `VCPU`, `MMSCH`, `LCM*`, `MIF`, `VREG`, `PE`, and `PPU`.
- SUVD gate state for codec and pipeline blocks: `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, codec-specific H.264/HEVC/VP9/AV1 variants, scaler/control blocks, `ENT`, `IME`, `EFC`, `SAOE`, `FBC_PCLK`, `FBC_CCLK`, `SCM_AV1`, and `SMPA`.
- Extended SUVD gate state in `*_CGC_GATE2`: AV1 encode/decode helpers, `MPBE*`, `MPC1`, `CDEFE`, AVM lanes, and next-generation SIT common/decode/encode blocks.
- SUVD control mode state in `*_CGC_CTRL`: per-block mode bits that likely control dynamic/static gating behavior for the corresponding hardware subblocks.

## Dependencies

This header has no `#include` dependencies in the visible range. It depends on consumers including it together with address/register offset headers for the same ASIC generation, because this file supplies only field shifts and masks, not register addresses.

The naming convention ties this file to AMDGPU VCN 5.0.0 register headers under `drivers/gpu/drm/amd/include/asic_reg/vcn/`. External code is expected to use Linux/AMDGPU register helper macros or raw bit operations with these constants.

The constants use `L`-suffixed hexadecimal literals. Consumers should treat them as register-width bit masks and avoid relying on signed arithmetic semantics for the high bit, especially values like `0x80000000L` in 32-bit fields.

## Risks and Edge Cases

The file appears generated and highly repetitive. Manual edits would be risky because corresponding `*_SHIFT` and `*_MASK` pairs must stay consistent and many register families intentionally share identical field layouts.

Some bit positions are intentionally sparse. For example, `UVD_CGC_GATE` skips bit `0x13`, `UVD_CGC_CTRL` skips bit `0x1e`, and `*_CGC_CTRL` groups jump from low mode fields to `FBC_PCLK` at shift `0x1c`, `FBC_CCLK` at `0x1d`, and `CDEFE_MODE` at `0x1e`. Consumers must preserve masks rather than assume contiguous field ranges.

Many families have identical field names but different register prefixes. Accidental use of a mask from one register family with another register address may compile cleanly and still program the wrong hardware field.

The `0x80000000L` masks in the `*_CGC_GATE` groups can be signed-negative on ABIs where `long` is 32 bits. Linux kernel builds generally handle such constants, but downstream tools or parsers should normalize them as unsigned 32-bit bit patterns.

The chunk boundary cuts through `SMP_SUVD_CGC_CTRL`, so this report cannot confirm the full shift/mask pair set for that register.

## Unresolved Cross-Chunk References

Lines after 2275 are required to complete `SMP_SUVD_CGC_CTRL`; this chunk only includes its shifts through `SITE_MODE`.

Subsequent chunks contain additional `*_CGC_CTRL` families, status/interrupt/register-ring-buffer fields, VCPU/LMI/JPEG/UMSCH/MES register fields, the closing address blocks, and the final include-guard `#endif`.

Register address definitions are not in this chunk. To map these masks to actual MMIO offsets, cross-reference companion VCN 5.0.0 register offset headers.

Consumer code that programs clock gating is outside this file. The operational meaning of gate bits, mode bits, reset ordering, and hardware sequencing must be resolved from AMDGPU VCN implementation files and hardware documentation.


### chunk_d1358696924f_0002 lines 2276-4763

# Chunk Research: chunk_d1358696924f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 2276-4763

## Scope

This chunk is a middle slice of the generated AMD VCN 5.0.0 shift/mask header. It contains C preprocessor constants for hardware register bit fields, using the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern.

The range starts inside the `SMP_SUVD_CGC_CTRL` register family, beginning at `SMP_SUVD_CGC_CTRL__EFC_MODE__SHIFT`, and ends immediately after the first shift macro for `UVD_JPEG_DEC_PF_CTRL` in the following `uvd_uvd_jmi0_uvd_jmi_dec` address block. It defines 2,151 macros in this slice: 1,071 shift constants and 1,080 mask constants. There are no functions, structs, enums, conditionals, loops, or executable statements.

## APIs And Data Defined

The exported API surface is the macro set for VCN/JPEG register field extraction and composition. Consumers pair these names with register offsets from `vcn_5_0_0_offset.h` and MMIO helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, `SOC15_WAIT_ON_RREG()`, and register dump helpers.

Visible register groups include:

- Boundary carry-in from `uvd_uvddec`: tail fields for `SMP_SUVD_CGC_CTRL`.
- Additional SUVD clock-gating controls: `SRE_SUVD_CGC_CTRL`, `UVD_SUVD_CGC_CTRL`, and `UVD_CGC_CTRL3`.
- VCPU/sys command and data mailbox fields: `UVD_GPCOM_VCPU_DATA0/1`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0/1`, and `UVD_GPCOM_VCPU_CMD`.
- Interrupt control and reporting fields for VCPU, SUVD, encoder VCPU, master interrupt, and system interrupt registers: `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` families.
- Firmware/driver handoff and ring state: `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_JOB_DONE`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_IOV_*`, `UVD_RB_ARB_CTRL`, context access registers, scratch registers, audio ring base/size, and power/status/control registers.
- Decode datapath and reset/status fields: MPEG2 registers, picture dimensions, pitch, base addresses, clock handshake, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, and `UVD_SUVD_CGC_STATUS`.
- `uvd_vcn_cdefe_cdefe_broadcast_dec0`: CDEFE SUVD clock-gating gate, gate2, and control fields.
- `uvd_ecpudec`: VCPU cache/noncache offset and size fields, VCPU control, processor ID, trace, and indirect index/data fields.
- `uvd_lmi_adpdec`: many local-memory-interface 64-bit BAR low/high registers for UDEC/LMI clients, VMID controls, latency counters, urgent/control/status/perfmon fields, swap controls, RBC VMIDs, MC credits, ADP indirect access, page-fault enable, and prefetch controls.
- `uvd_uvd_jpeg0_jpegnpdec`: JPEG control, ring buffer base/read/write/size, decode count, SPS info, reset timer, scratch, interrupt enable/status, tier controls, and tier status.
- `uvd_uvd_jpeg_sclk0_jpegnpsclkdec`: JPEG output buffer pointers, pitch/UV pitch, GFX8/GFX10 tiling and address configuration, address mode, output dimensions, JPEG GPCOM command/data, scratch, and JPEG soft reset.
- `uvd_uvd_jrbc0_uvd_jrbc_dec`: JPEG ring-buffer controller write/read pointers, RB control, IB size/update, urgent control, conditional-read timers, soft reset, status/error/trap/interrupt bits, buffer status, preempt command, preempt fence data, RB size, and scratch.
- Boundary carry-out into `uvd_uvd_jmi0_uvd_jmi_dec`: only `UVD_JPEG_DEC_PF_CTRL__DEC_PF_HANDLING_DIS__SHIFT` is visible in this chunk.

## Control Flow

There is no runtime control flow. The only ordering is textual and generated: register comments are grouped by address block, followed by bit shift constants and mask constants for each field.

The indirect consuming flow is:

1. VCN/JPEG driver code includes `vcn_5_0_0_offset.h` and this `vcn_5_0_0_sh_mask.h` header.
2. Driver code reads or prepares a 32-bit register value.
3. It uses the `*_MASK` and `*_SHIFT` macros to test, clear, insert, or wait on specific hardware fields.
4. The resulting value is written to the VCN or JPEG hardware register, or decoded for status/interrupt/reset handling.

## State And Data Effects

This header chunk has no mutable state and performs no reads or writes. Its macros become compile-time constants in consuming C files.

The hardware state affected by consumers includes:

- Clock-gating modes and status for UVD/SUVD/CDEFE subblocks.
- VCN command mailboxes and firmware-driver message acknowledgement.
- Interrupt enable/status/ack bits for VCPU, encoder, SUVD, system, master, and JPEG paths.
- VCN unified ring and auxiliary ring buffer base addresses, sizes, pointers, arbitration, context IDs, and scratch registers.
- Decode pipeline configuration, dimensions, MPEG2-related fields, and output buffer addressing.
- VCPU cache/noncache aperture setup and indirect VCPU register access.
- LMI client BARs, VMID assignment, arbitration, latency, urgent behavior, swap mode, credits, page-fault handling, and prefetch controls.
- JPEG decode ring control, JPEG address/tiling mode, pitch, output dimensions, soft reset, JRBC preemption, conditional polling timers, and JRBC status/error reporting.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h`.
- Direct include users visible in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_2.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_2.c`
- VCN 5.0 files use this header family for status, soft-reset, ring, command, interrupt, and power-gating register programming.
- JPEG 5.0 files use this header family for JRBC ring registers, JPEG interrupt/status registers, JPEG address mode, GFX10 address config, tiling-surface registers, and pitch registers.
- Field names here depend on the generated AMD register database. The authoritative field meanings, reset values, and reserved-bit rules are outside this chunk.

## Risks And Invariants

- Numeric shifts and masks are an ASIC contract. A one-bit change can compile cleanly while programming the wrong hardware field.
- Macro spelling is part of the source API. Generated names such as `UVD_LMI_MIF_PRIVACY_CHROMA_64BIT_BAR_HIGH__ADDR_MASK` and repeated indexed families must remain exact for direct references and possible token-pasting patterns.
- The chunk contains many repeated low/high 64-bit BAR pairs and indexed resources. Off-by-one or copied-prefix mistakes would target the wrong LMI client, cache aperture, ring, scratch register, or JPEG buffer.
- Mask constants must match their shifts. Review should verify mask width and position together; checking only the field name is not enough.
- All-ones masks such as `0xFFFFFFFFL` are expected for full-width data, address, scratch, and fence fields. They should not be treated as placeholder values.
- Interrupt status and ack fields are high risk because some hardware blocks use write-one-to-clear or paired enable/status/ack conventions. The header does not encode those access semantics.
- Reset and clock-gating fields are high risk because a wrong mask can leave VCN/JPEG blocks stuck in reset, ungated, or inaccessible during power transitions.
- This is a generated header, so manual edits would create drift from the register specification and from sibling generated offset/default headers.

## Unresolved Cross-Chunk References

- The `SMP_SUVD_CGC_CTRL` register starts before line 2276. This chunk lacks its first shift macros for `SRE_MODE` through `SITE_MODE` and must be merged with the previous chunk for a complete field list.
- The enclosing `uvd_uvddec` address block begins earlier in the file, so this chunk does not show the start of the block or earlier VCN top/clock-gating definitions.
- The `uvd_uvd_jmi0_uvd_jmi_dec` block continues after line 4763. Only the first `UVD_JPEG_DEC_PF_CTRL` field shift is visible here; the remaining prefetch-control masks and later JMI/LMI JPEG controls are in the next chunk.
- Address-level interpretation requires `vcn_5_0_0_offset.h`; this chunk gives field positions but not register addresses.
- Runtime access semantics require the consuming VCN/JPEG driver code and hardware specification. This chunk does not indicate which fields are read-only, write-one-to-clear, reserved, power-gated, or firmware-owned.


### chunk_0418f3c15e27_0003 lines 4764-7374

# Chunk Research: chunk_0418f3c15e27_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 4764-7374

## Scope And Purpose

This chunk is a large middle/tail slice of the generated AMD VCN 5.0.0 shift/mask header. It contains C preprocessor constants for hardware register bitfields only. There are no functions, structs, enums, executable statements, local variables, or direct runtime side effects in this range.

The visible API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Callers pair these definitions with companion register-address constants from `vcn_5_0_0_offset.h` and AMDGPU register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

Within lines 4764-7374 there are 2129 `#define` lines: 1074 shift definitions and 1055 mask definitions. The range starts immediately after the first `UVD_JPEG_DEC_PF_CTRL` shift line, so that register is boundary-split. The range ends partway through `UVD_MEMCHECK_VCPU_INT_STAT`; its remaining masks and following ACK definitions are outside this chunk.

## Register Family Map

- Lines 4764-4911 continue `addressBlock: uvd_uvd_jmi0_uvd_jmi_dec`. These macros describe JPEG decode prefetch, JRBC/JPEG LMI arbitration controls, JPEG/JRBC drop controls, VMID fields, 64-bit BAR low/high halves for JPEG preempt fences, JRBC ring buffers, JRBC memory writes, JPEG read/write apertures, JRBC IB apertures, JMI swap controls, and JMI atomic write controls.
- Lines 4913-5014 cover `addressBlock: uvd_uvd_jmi_common_dec`. This block exposes JADP/JMI urgent control, JMI arbiter stall/urgent controls, JPEG memcheck safe-address/clamping registers, JMI latency/performance counters, clean status, and `UVD_JMI_CNTL` power-gating status.
- Lines 5016-5215 cover `addressBlock: uvd_uvd_jpeg_common_dec`. These registers define JPEG soft-reset status, system interrupt enable/status/ack pairs, JPEG memcheck interrupt enable/status/ack pairs, JPEG master interrupt enable, IH routing controls, and JRBBM arbiter controls.
- Lines 5217-5314 cover `addressBlock: uvd_uvd_jpeg_common_sclk_dec`. This is the JPEG clock-gating and performance-bank section: `JPEG_CGC_GATE`, `JPEG_CGC_CTRL`, `JPEG_CGC_STATUS`, common/decoder/encoder memory clock-gating controls, and JPEG performance bank configuration, event selection, and counters.
- Lines 5316-5946 cover `addressBlock: uvd_uvd_pg_dec`. This is the broad VCN power-management and top-level control section: IPX DLDO configuration/status, VCN/JPEG power status, MC DJPEG space fields, DPG indirect index/data/mask/pause, scratch registers, DPG VCPU cache apertures, register filter/security violation reporting, firmware/PF status, VCPU error detection/reporting registers, MMSCH/atomic address-space controls, GFX address config, GP counters, VCLK/DCLK deep-sleep controls, feature capability bits, GPUIOV and RAS status, version fields, doorbell controls, AGDB controls/masks, ring-buffer enable/write-pointer controls, and ring pointer registers.
- Lines 5948-5969 cover `addressBlock: uvd_mmsch_dec`. This small virtual-function MMSCH area defines VMID, context address/size, and host/response mailbox fields.
- Lines 5971-6213 cover `addressBlock: uvd_vcn_umsch_dec`. These macros describe UMSCH MES and scheduler control, AGDB write pointers, four mailbox/response pairs, spare registers, UTCL1 control, MES busy flags, UMSCH ring base/size/rptr/wptr, master interrupt and IH routing, UMSCH system interrupt enable/status/ack/source, IH context control, UMSCH force controls, and MES reset control.
- Lines 6215-6753 cover `addressBlock: uvd_vcn_cprs64dec`. This is the MES processor register block: program counter and trap/vector starts, machine control, pipe priority counters, per-pipe priorities, interrupt enables and data registers, scratch/index/data registers, RISC-style machine CSRs (`MSTATUS`, `MEPC`, `MCAUSE`, `MBADADDR`, `MIP`, `MISA`, vendor/arch/implementation/hart IDs), instruction/data cache operation controls, cycle/time/retired-instruction counters, general-purpose register pairs, local aperture/base/mask registers, performance count control, pending interrupt, and 16 data-cache aperture base/mask/control triplets.
- Lines 6755-6799 cover `addressBlock: uvd_vcn_hypdec`. These fields provide MES instruction/data base low/high registers, mirrored `MIBASE`/`MDBASE` values, instruction/data base control, and instruction/data bounds.
- Lines 6801-6915 cover `addressBlock: uvd_slmi_adpdec`. This block defines eight MMSCH non-cacheable 64-bit BAR pairs, packed VMID fields for NC0-NC7, LMI MMSCH control fields, MMSCH LMI status, UMSCH IOV active function ID, and UMSCH LMI status.
- Lines 6917-7090 cover `addressBlock: uvdctxind`. These are context-indirect clock-gating and scratch/control registers: `UVD_CGC_MEM_CTRL`, `UVD_CGC_CTRL2`, memory deep-sleep and shutdown controls, software scratch registers 00-15, IH semaphore control, and miscellaneous feature control.
- Lines 7092-7374 start `addressBlock: lmi_adp_indirect`. The visible portion contains LMI CRC registers, `UVD_LMI_SWAP_CNTL2`, `UVD_MEMCHECK_SYS_INT_EN`, `UVD_MEMCHECK_SYS_INT_STAT`, `UVD_MEMCHECK_SYS_INT_ACK`, `UVD_MEMCHECK_VCPU_INT_EN`, and the first part of `UVD_MEMCHECK_VCPU_INT_STAT`.

## APIs And Exported Surface

The chunk exports register-field constants used by VCN 5.0.x driver code. Local include users include `jpeg_v5_0_0.c`, `jpeg_v5_0_1.c`, `jpeg_v5_0_2.c`, `vcn_v5_0_0.c`, `vcn_v5_0_1.c`, and `vcn_v5_0_2.c`, all of which include both `vcn_5_0_0_offset.h` and this shift/mask header.

Important exported macro groups include:

- LMI/JMI/JRBC/JPEG register fields for ring-buffer and indirect-buffer address programming, VMID selection, byte swapping, arbitration waits, burst sizing, preempt fences, and atomic writes.
- JPEG interrupt fields for normal system interrupts, memcheck interrupts, master interrupt enablement, and interrupt-handler routing/status.
- Clock/power fields for JPEG clock gating, VCN/JPEG power status, DPG pause/cache configuration, VCLK/DCLK deep sleep, register filtering, security violation reporting, and feature bits.
- Doorbell and ring-buffer fields for JPEG and VCN rings, including RB1-RB4, UMSCH RB, common RB DB controls, AGDB controls/masks, RB enable fields, write-pointer controls, and read/write pointer registers.
- UMSCH/MES fields for scheduler mailboxes, system interrupts, ring state, reset/force controls, MES instruction/data bases, CSRs, counters, interrupt data, GP registers, and cache apertures.
- LMI adapter and memcheck fields for MMSCH non-cacheable windows, VMIDs, status, swap control, CRC readouts, and error enable/status/ack bitmaps.

The macros are stable compile-time names, not callable APIs. Their practical contract is exact bit layout: downstream code may compile correctly while behaving incorrectly if a shift/mask is wrong.

## Control Flow

There is no runtime control flow. The only execution-time behavior comes from driver code outside this header that reads, writes, or read-modify-writes registers using these constants.

The declarative ordering follows generated register order grouped by address block. Repeated patterns are prominent:

- Many low/high 64-bit BAR registers expose one full-width `BITS_31_0` or `BITS_63_32` field.
- Interrupt families use enable, status, and ack registers with closely related field names and bit positions.
- Scratch, mailbox, ring pointer, CRC, counter, and data registers often expose a single 32-bit payload field.
- MES aperture registers repeat base/mask/control triplets for apertures 0-15.

## State And Data Effects

This chunk defines no software state and performs no I/O by itself. It models hardware state layout for:

- JPEG/JRBC memory-facing state: BARs, VMIDs, memory swap modes, arbitration, burst sizes, drops, preemption fence targets, and atomic write properties.
- Interrupt state: enable bits, status bits, ack bits, IH client/source select fields, soft-reset completion bits, and master interrupt enable bits.
- Clock and power state: clock-gate enables/status, memory clock-gating/deep-sleep/shutdown controls, power status flags, DPG pause/cache controls, and deep-sleep clock controls.
- Firmware/virtualization/security state: firmware version fields, PF status, GPUIOV status, register filter enables, security violation reporting, VCPU error detection and error instruction addresses.
- Queueing and scheduler state: doorbell offsets/enables, ring pointer registers, UMSCH mailbox/response registers, UMSCH/MES busy/reset/force fields, and MES pipe priority state.
- Memory protection/diagnostic state: safe-address/clamping controls, memcheck enable/status/ack bitmaps, LMI CRC registers, MMSCH LMI status, and UMSCH LMI status.

Full-width masks such as `0xFFFFFFFFL` appear frequently and should be treated as intentional 32-bit payload fields rather than absent subfielding.

## Dependencies And Integration Points

- Direct syntactic dependency is only the C preprocessor and the header guard opened earlier in the file.
- Semantic correctness depends on the AMD VCN 5.0.0 hardware register database that generated this file.
- Actual MMIO/indirect-register addresses are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h`; this `_sh_mask.h` chunk only gives field positions.
- AMDGPU call sites combine these masks/shifts with register access macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and VCN/UMSCH-specific wrappers.
- The UMSCH/MES field names are also relevant to `umsch_mm_v4_0.c`, which programs `VCN_MES_CNTL` fields such as `MES_INVALIDATE_ICACHE`, pipe reset/active flags, and halt/step controls.
- Generated naming conventions matter. Parsers must preserve doubled suffixes where a hardware field name itself contains words like `MASK`, `STATUS`, or `CTRL`.

## Risks And Failure Modes

- Boundary truncation: line 4764 begins after `UVD_JPEG_DEC_PF_CTRL__DEC_PF_HANDLING_DIS__SHIFT`, so a complete register-level report needs the prior chunk. Line 7374 ends before the full `UVD_MEMCHECK_VCPU_INT_STAT` mask set and later VCPU ACK definitions.
- Generated-header drift is high risk. A one-bit error in a mask or shift can silently target the wrong hardware behavior while all C code still compiles.
- Repeated register families are easy to mis-index. `NC0`-`NC7`, `RB1`-`RB4`, AGDB 0-5, mailbox 0-3, aperture 0-15, and scratch 00-15 names are structurally similar but distinct.
- Enable/status/ack interrupt families are deliberately similar but not interchangeable. Writing an ACK mask where an enable mask is expected, or reading a status macro from the wrong family, can break interrupt handling.
- Access semantics are not encoded. The macros do not indicate read-only, write-one-to-clear, sticky, destructive-on-read, indirect-indexed, reset-sensitive, firmware-owned, or sequencing-sensitive fields.
- UMSCH/MES and DPG controls are sequencing-sensitive in likely consumers. Reset, halt, cache invalidate, mailbox, ring base, and interrupt setup must be coordinated with firmware and scheduler state outside this header.
- Address-space and VMID fields affect GPU memory access isolation. Misprogramming BAR low/high halves, VMIDs, swap controls, or memcheck safe addresses can produce hangs, data corruption, or isolation failures.
- Several fields expose reserved/spare or status-like hardware bits. Driver code should avoid treating such fields as normal policy knobs without matching hardware documentation.

## Unresolved Cross-Chunk References

- The beginning of `UVD_JPEG_DEC_PF_CTRL` is immediately before this range, including `DEC_PF_HANDLING_DIS__SHIFT` at line 4763.
- The remainder of `UVD_MEMCHECK_VCPU_INT_STAT` and subsequent `UVD_MEMCHECK_VCPU_INT_ACK` definitions are after line 7374.
- The file header, include guard opening, earlier VCN/JPEG/JRBC register families, and final include guard close are outside this chunk.
- Companion register offset definitions in `vcn_5_0_0_offset.h` are required to map these field definitions to real MMIO or indirect register addresses.
- Higher-level driver sequencing for JPEG setup, VCN power management, UMSCH/MES programming, interrupts, memcheck handling, virtualization, and RAS recovery is outside this generated header.


### chunk_cdb4d9d65121_0004 lines 7375-7666

# Chunk Research: chunk_cdb4d9d65121_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 7375-7666

## Scope

This chunk is the final slice of the generated AMD VCN 5.0.0 shift/mask header. It contains preprocessor `#define` constants for UVD/VCN memory-check interrupt status and acknowledge register fields, followed by the closing `#endif` for the header guard. There are no C functions, structs, enums, declarations, branches, loops, or executable statements in this range.

The range starts in the middle of the `UVD_MEMCHECK_VCPU_INT_STAT` register-field block, after earlier shift definitions for the same register. It then defines the full visible mask half of `UVD_MEMCHECK_VCPU_INT_STAT`, the full `UVD_MEMCHECK_VCPU_INT_ACK` block, and the complete `UVD_MEMCHECK2_{SYS,VCPU}_INT_{STAT,ACK}` blocks.

## APIs And Data Defined

- The public API is generated C preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define bit positions for single-bit fields in 32-bit memory-check interrupt registers.
- `_MASK` values define the corresponding pre-positioned bit masks.
- These are field-layout constants, not MMIO offsets. The matching offset constants for this ASIC generation are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h`, where the related registers are `ixUVD_MEMCHECK_VCPU_INT_STAT`, `ixUVD_MEMCHECK_VCPU_INT_ACK`, `ixUVD_MEMCHECK2_SYS_INT_STAT`, `ixUVD_MEMCHECK2_SYS_INT_ACK`, `ixUVD_MEMCHECK2_VCPU_INT_STAT`, and `ixUVD_MEMCHECK2_VCPU_INT_ACK`.
- `UVD_MEMCHECK_VCPU_INT_STAT` exposes low/high error bits for older memory-check sources: `RE`, `IT`, `MP`, `DB`, `DBW`, `CM`, `MIF_REF`, `VCPU`, `MIF_DBW`, `MIF_CM_COLOC`, `MIF_BSP0`, `MIF_BSP1`, `SRE`, and `IT_RD`.
- `UVD_MEMCHECK_VCPU_INT_ACK` mirrors those same sources as acknowledge bits, using identical bit positions and masks to the visible status layout.
- `UVD_MEMCHECK2_SYS_INT_STAT` and `UVD_MEMCHECK2_SYS_INT_ACK` define a second memory-check interrupt register family for system-side read errors and acknowledgements: `CM_RD`, `DB_RD`, `MIF_RD`, `IDCT_RD`, `MPC_RD`, `LBSI_RD`, `RBC_RD`, `MIF_BSP2`, `MIF_BSP3`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`.
- `UVD_MEMCHECK2_VCPU_INT_STAT` and `UVD_MEMCHECK2_VCPU_INT_ACK` define the VCPU-side version of the same second memory-check family. They use the same field names as the SYS variants but a different packed placement for the later fields.

## Control Flow

This chunk has no local runtime control flow. It affects driver behavior indirectly:

1. VCN 5.0.0 driver code or diagnostics include this header with the matching offset header.
2. Register helper macros can token-paste register and field names to find the visible `_MASK` and `__SHIFT` constants.
3. Consumers use the constants to test status bits, compose acknowledge writes, or extract individual memory-check interrupt causes from a 32-bit register value.
4. MMIO access is performed elsewhere through AMDGPU register read/write helpers; this header only supplies compile-time bit layout.

No direct references to these exact `UVD_MEMCHECK*INT*` field macros were visible under the local AMDGPU/KFD C source tree during this chunk research, so they appear to be generated hardware ABI definitions that may be used by future code, debug paths, tooling, or downstream consumers.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- Status macros describe latched memory-check error state for VCN/UVD sub-blocks. Names indicate low/high address-bound or region errors for memory clients such as command/message blocks, database paths, bitstream paths, scaler paths, prefetch, reference/MIF paths, and the VCPU.
- Acknowledge macros describe bits likely written by consumers to clear or acknowledge matching interrupt status. The exact write-one-to-clear or write semantics are not stated in this chunk and must be taken from hardware documentation or consumer code.
- `UVD_MEMCHECK_VCPU_INT_STAT` and `UVD_MEMCHECK_VCPU_INT_ACK` are symmetric in the visible range: each error source has the same bit index and mask in the status and ack register.
- `UVD_MEMCHECK2_SYS_INT_STAT` and `UVD_MEMCHECK2_SYS_INT_ACK` are also symmetric with each other.
- `UVD_MEMCHECK2_VCPU_INT_STAT` and `UVD_MEMCHECK2_VCPU_INT_ACK` are symmetric with each other, but not with the SYS variant for all fields. In SYS, `MIF_BSP2` starts at bit 22 and the final fields run through bits 30-31; in VCPU, `MIF_BSP2` starts at bit 18 and the final fields end at bits 26-27.
- Several bit positions are intentionally unused or reserved in the visible maps. For example, `UVD_MEMCHECK_VCPU_INT_*` skips bits 26-29, `UVD_MEMCHECK2_SYS_INT_*` skips bits 12-15 and 18-21, and `UVD_MEMCHECK2_VCPU_INT_*` skips bits 12-15 and 28-31.

## Dependencies

- Direct dependency: the C preprocessor and compile-time constant folding.
- Matching register offsets: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h` supplies the `ix...` offsets for these register names.
- Consumer helpers: AMDGPU-style field macros and MMIO helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, and related indexed-register accessors can consume the shift/mask definitions.
- Cross-version context: earlier VCN headers, including `vcn_3_0_0_sh_mask.h`, `vcn_4_0_0_sh_mask.h`, and `vcn_4_0_3_sh_mask.h`, contain similar `UVD_MEMCHECK*` families. They are useful for comparison but are not authoritative for VCN 5.0.0 field placement.
- Semantic dependency: hardware documentation or generated AMD register database data is needed for reset values, legal write values, interrupt-clear behavior, and the exact meaning of each memory-check client abbreviation.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong mask or shift can make interrupt handling read the wrong memory-check source or acknowledge the wrong error bit.
- Every visible field should keep its status/ack pairing within the same register family. The chunk shows exact symmetry for `VCPU_INT_STAT` versus `VCPU_INT_ACK`, `MEMCHECK2_SYS_INT_STAT` versus `MEMCHECK2_SYS_INT_ACK`, and `MEMCHECK2_VCPU_INT_STAT` versus `MEMCHECK2_VCPU_INT_ACK`.
- SYS and VCPU layouts in the `MEMCHECK2` family must not be assumed identical. The names are similar, but the bit positions diverge for `MIF_BSP2`, `MIF_BSP3`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`.
- High-bit masks such as `0x80000000L` are expected for bit 31 fields like `IT_RD_HI_ERR`, `IT_RD_HI_ACK`, `PREF_HI_ERR`, and `PREF_HI_ACK`.
- Reserved gaps are meaningful. Filling or compacting skipped bit ranges would change the hardware ABI.
- Because these constants describe interrupt status and acknowledgement registers, incorrect use can cause lost error reporting, uncleared interrupts, false diagnostics, or acknowledgements against the wrong VCN memory client.
- Manual edits to generated shift/mask headers are high risk unless regenerated and checked against the matching VCN 5.0.0 offset header and ASIC register source.

## Unresolved Cross-Chunk References

- Lines before 7375 contain the earlier `UVD_MEMCHECK_VCPU_INT_STAT` shift definitions for `RE` through `MIF_CM_COLOC`. This chunk begins at `MIF_BSP0_LO_ERR__SHIFT`, so the full status block requires the previous chunk.
- The previous chunk also contains the end of `UVD_MEMCHECK_VCPU_INT_EN`, which likely controls whether these memory-check interrupt sources can signal.
- The file prologue, include guard name, license, and generation metadata are outside this chunk. This chunk only shows the final `#endif`.
- Register addresses are not defined here; the corresponding `ixUVD_MEMCHECK*` offsets live in `vcn_5_0_0_offset.h`.
- Runtime code that sequences status reads, interrupt enables, and ack writes is outside this chunk. This range does not prove whether ack bits are write-one-to-clear, write-one-to-ack, or have other hardware side effects.
- Complete per-file analysis should merge this report with adjacent chunk reports to verify that the partially split `UVD_MEMCHECK_VCPU_INT_STAT` block is complete and that the header guard/prologue matches the closing `#endif`.

