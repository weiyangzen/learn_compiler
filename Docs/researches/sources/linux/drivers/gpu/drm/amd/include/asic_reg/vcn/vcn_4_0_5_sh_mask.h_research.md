# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6a540a905319_0001: lines 1-2277
- chunk_4465f2ab7b1b_0002: lines 2278-4740
- chunk_e7dc1aa40c6a_0003: lines 4741-7308
- chunk_56cd3a1e741c_0004: lines 7309-8614

## Synthesized Findings

### chunk_6a540a905319_0001 lines 1-2277

# Chunk Research: chunk_6a540a905319_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 1-2277

## Scope

This chunk is the opening slice of the generated AMD VCN 4.0.5 shift/mask header. It starts with the AMD MIT-style license, opens the `_vcn_4_0_5_SH_MASK_HEADER` include guard, and begins the `uvd_uvddec` address block.

The range is data-only C preprocessor content. It contains no structs, functions, enums, inline helpers, executable statements, or local storage. Its purpose is to publish bit positions and bit masks for VCN/UVD clock-gating and submodule clock-control registers. The visible definitions cover `UVD_CGC_GATE`, `UVD_CGC_CTRL`, many `*_SUVD_CGC_GATE` registers, many `*_SUVD_CGC_GATE2` registers, and the first visible `*_SUVD_CGC_CTRL` registers through the start of `SAOE_SUVD_CGC_CTRL`. The chunk ends in the middle of the `SAOE_SUVD_CGC_CTRL` shift list at `SAOE_SUVD_CGC_CTRL__SIT_NXT_ENC_MODE__SHIFT`; its masks and later fields are outside this requested line range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,202 visible `#define` lines, including the include guard macro. The rest are register-field constants consumed by C sources through normal preprocessor inclusion.
- `UVD_CGC_GATE` defines one-bit gate fields for legacy/core VCN blocks: `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, memory-interface paths, decode subblocks, `WCB`, `VCPU`, `MMSCH`, `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, and `PPU`.
- `UVD_CGC_CTRL` defines mode and timing fields for the top-level clock-gating controller: dynamic clock mode, delay timers, off delay, per-subblock mode bits, and top-level modes including `MMSCH_MODE`.
- The first `*_SUVD_CGC_GATE` family uses the same 32-bit layout across many register prefixes: `AVM`, `CDEFE`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. Visible fields include generic submodules (`SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `SMPA`), codec-specific paths (`H264`, `HEVC`, `VP9`, `AV1`), and frame-buffer compression clocks (`FBC_PCLK`, `FBC_CCLK`).
- The `*_SUVD_CGC_GATE2` family adds second-word gate fields for newer or split blocks: `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, `SIT_NXT_CMN`, `SIT_NXT_DEC`, `SIT_NXT_ENC`, `SMPN_ENC`, and `SMPN_DEC`. Most prefixes share the same layout; `UVD_MPBE0_SUVD_CGC_GATE2` and `UVD_MPBE1_SUVD_CGC_GATE2` visibly expose only a reduced subset in this chunk.
- The visible `*_SUVD_CGC_CTRL` family starts at line 1830 and defines mode bits for `AVM`, `CDEFE`, `DBR`, `EFC`, `ENT`, `IME`, `MPC1`, `PPU`, and the start of `SAOE`. The common mode layout maps decode/encode submodule modes to bits 0-22, reserves a gap, then defines `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE` at high bits.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants used by VCN/JPEG driver code to construct bit masks, shift values into fields, clear fields, and poll hardware register state.

The typical consuming flow is:

1. A VCN 4.0.5 source file includes `vcn_4_0_5_offset.h` for register addresses and this `vcn_4_0_5_sh_mask.h` file for field masks and shifts.
2. Driver code reads an MMIO register with a `RREG32_SOC15`-style helper.
3. The code sets or clears fields using the `*_MASK` macros and shifts literal values with `*__SHIFT`.
4. The code writes the updated register with `WREG32_SOC15` or waits for a masked state with a SOC15 wait helper.

Observed direct consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.c`, which includes this header and uses `UVD_CGC_CTRL`, `UVD_CGC_GATE`, and `UVD_SUVD_CGC_GATE` definitions during clock-gating setup, and `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c`, which also includes the same mask header.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register state: whether VCN/UVD clock domains are gated, which submodules participate in clock gating, and whether clock-gating behavior is dynamic or controlled by explicit mode bits.
- Consumer state affected by these definitions includes VCN top-level clock gating, decode core gating, codec-specific decode/encode paths, AV1/HEVC/VP9/H.264 paths, MPBE blocks, FBC clocks, and submodule mode programming.
- `*_MASK` constants are already shifted into their final bit position. `*__SHIFT` constants provide the bit index for code that needs to insert non-one-bit values or build fields from literals.
- Because these are generated hardware contracts, the macro names are part of the API. Token-pasting and direct references in VCN/JPEG driver code rely on exact register and field spelling.

## Dependencies

- The matching address/offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_offset.h`; this chunk supplies only field masks and shifts, not MMIO register offsets.
- Direct VCN 4.0.5 consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.c`, which includes this file and uses visible macros in register read/modify/write sequences for CGC control and gates.
- Direct JPEG 4.0.5 consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c`, which includes this header for shared VCN/JPEG register-field definitions.
- Register access depends on the AMDGPU SOC15 helpers and generated register-name aliases from the offset header, for example `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_WAIT_ON_RREG`, and `regUVD_CGC_*` names used by consumers.
- The underlying hardware dependency is the VCN 4.0.5/UVD register specification. This file is generated from that external ASIC register database; the generator and source database are not visible in this chunk.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A one-bit shift or mask error can gate the wrong hardware block, leave a required clock disabled, or keep power/clock domains active when the driver expects them to be gated.
- Top-level `UVD_CGC_GATE` and `UVD_CGC_CTRL` masks are consumed in multi-bit clear/set expressions. A wrong mask can silently affect unrelated register fields during read/modify/write.
- The repeated `*_SUVD_CGC_GATE` and `*_SUVD_CGC_GATE2` blocks look mechanically identical, but a consumer may use a specific prefix for a specific hardware block. Copying a field set between prefixes without preserving exact generated names can compile incorrectly or fail to compile.
- The high-bit masks use `L`-suffixed constants such as `0x80000000L`. Consumers should continue using unsigned-width register variables, as seen in VCN code, to avoid sign-extension surprises in intermediate expressions on unusual build configurations.
- Some visible layouts intentionally contain gaps, such as missing bits 0x17-0x1b in the `*_SUVD_CGC_CTRL` mode layout before `FBC_PCLK` and `FBC_CCLK`. Gap-filling by hand would not be safe.
- This requested range is not a complete standalone header: the include guard closes much later in the 8,614-line file, and the final visible register block is incomplete.
- Static analysis that expects each register section to contain both shifts and masks must account for chunk boundaries; `SAOE_SUVD_CGC_CTRL` is cut after shifts and before the corresponding masks in this chunk.

## Unresolved Cross-Chunk References

- Lines after 2277 contain the rest of `SAOE_SUVD_CGC_CTRL`, additional `*_SUVD_CGC_CTRL` sections, later VCN/JPEG field definitions, and the closing `#endif`.
- The chunk exposes field semantics but not register addresses. Full address resolution requires `vcn_4_0_5_offset.h` and the SOC15 base-index/address machinery.
- The exact generated-source rationale for repeated layouts, reduced `UVD_MPBE*` gate2 subsets, and reserved gaps is outside this chunk.
- The complete behavior of VCN/JPEG clock-gating flows depends on consuming source files beyond this header, especially the surrounding functions in `vcn_v4_0_5.c` after the visible include and clock-gating snippets.
- Whole-file validation must merge this chunk with later chunks before deciding whether all register sections have complete shift/mask pairs.


### chunk_4465f2ab7b1b_0002 lines 2278-4740

# Chunk Research: chunk_4465f2ab7b1b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 2278-4740

## Scope

This chunk is a generated AMDGPU VCN 4.0.5 register bitfield header slice. It contains C preprocessor `#define` constants for register field shifts and masks only; it defines no functions, structs, enums, storage, or executable logic.

The range starts inside the `SAOE_SUVD_CGC_CTRL` register definition, covers a large set of UVD/SUVD clock-gating, interrupt, command, ring-buffer, VCPU, MPC, RBC, semaphore, and LMI register fields, and ends at `UVD_LMI_PERFMON_COUNT_HI`. The next register, `UVD_LMI_ADP_SWAP_CNTL`, begins immediately after this chunk.

## APIs And Constants

The public surface in this chunk is the macro namespace consumed by AMDGPU VCN driver code through normal C includes. Each register field is exposed as:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`, the mask for isolating the field in a 32-bit register value.

Major groups visible in this range:

- `SAOE_SUVD_CGC_CTRL` tail and complete `SCM_`, `SDB_`, `SIT0_NXT_`, `SIT1_NXT_`, `SIT2_NXT_`, `SIT_`, `SMPA_`, `SMP_`, `SRE_`, `UVD_MPBE0_`, `UVD_MPBE1_`, and `UVD_SUVD_CGC_CTRL` clock-gating controls. These define mode bits for decode/encode sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `SMPA`, `MPBE0/1`, AV1 blocks, `MPC1`, `AVM_0/1`, and FBC/CDEFE clocks.
- `UVD_CGC_CTRL3`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, and `UVD_SUVD_CGC_STATUS2` clock-control/status masks for core, decode, encode, LMI, MPC, VCPU, MMSCH, and codec-specific activity bits.
- `UVD_GPCOM_*` command/data registers for host/firmware command exchange, including `CMD_SEND`, command payload, command source, and full-width data registers.
- Interrupt enable/status/ack macros for `UVD_VCPU_INT_*`, `UVD_SUVD_INT_*`, `UVD_SUVD_INT_*2`, `UVD_SYS_INT_*`, and `UVD_MASTINT_EN`. These cover PIF address errors, semaphore timeouts, ring-buffer software interrupts, RBC privilege faults, LBSI/UDEC/SUVD/LMI/MIF events, firmware driver messages, AVM events, and master interrupt gates.
- Decode/job/ring-buffer programming registers such as `UVD_JOB_DONE`, `UVD_JOB_START`, `UVD_CBUF_ID`, `UVD_CONTEXT_ID*`, `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RB_ARB_CTRL`, and `UVD_RBC_*`.
- Video decode parameter and scratch registers such as `UVD_YBASE`, `UVD_UVBASE`, `UVD_PITCH`, `UVD_WIDTH`, `UVD_HEIGHT`, `UVD_PICCOUNT`, `UVD_MPEG2_*`, `UVD_MPRD_INITIAL_XY`, buffer-base/size registers, `UVD_SCRATCH_NP`, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.
- Control/reset registers including `UVD_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_VCPU_CNTL`, `UVD_MPC_CNTL`, `UVD_RBC_RB_CNTL`, `UVD_SEMA_CNTL`, `UVD_ENGINE_CNTL`, `UVD_LMI_CTRL`, and `UVD_LMI_CTRL2`.
- Address-block sections explicitly marked by comments: `uvd_ecpudec`, `uvd_uvd_mpcdec`, `uvd_uvd_rbcdec`, and `uvd_lmi_adpdec`.
- VCPU cache and non-cache aperture macros for offsets, sizes, VMIDs, indirect access, trace, PRID, run/stall, reset, abort, clock enable, timeout, and command-interface reset controls.
- MPC memory/cache and performance macros including byte-swap controls for reference slots, luma/chroma search/hit counters, mux/ALU set controls, pitch, performance counters, and indirect index/data registers.
- RBC command processor/ring-buffer macros for IB size, ring control, read-pointer address, VCPU access, urgent read priority, write-pointer polling, buffer status, and swap controls.
- Semaphore macros for command, 48-bit split address fields, timeout status/clear, and signal/wait timeout counters.
- LMI ADP 64-bit BAR low/high register macros for many engines and clients: RE, IT, MP, CM, DB, DBW, IDCT, MPRD S0/S1, MPC, RBC RB/IB, LBSI, VCPU non-cache/cache regions, CENC, SRE, MIF GPGPU/current/ref/DBW/CM coloc/BSP/BSD/SCLR/image-paste/privacy channels, plus `UVD_LMI_SPH_64BIT_BAR_HIGH`.
- LMI arbitration, VMID, latency, sideband/status, urgent, coherency, reset, clean/idle status, and performance-monitor macros through `UVD_LMI_PERFMON_COUNT_HI`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time inclusion flow is linear: including this header makes the shift/mask macros available to C code that programs VCN registers.

The implied driver control flow that consumes these constants is outside the chunk:

- Power-management paths compose clock-gating and clock-status values from the `*_CGC_*` macros.
- Firmware communication paths write `UVD_GPCOM_*` command/data registers and poll or route status bits.
- Interrupt paths configure enable bits, inspect status bits, and write matching ack bits.
- Ring-buffer setup paths program base, size, write-pointer polling, swap, and arbitration registers.
- Reset/resume paths assert/deassert soft reset and block reset bits, then wait on status and clean/idle bits.
- VCPU boot paths program cache/non-cache apertures, VMIDs, VCPU control, and trace/indirect access registers.
- LMI paths program memory aperture BARs, coherency, urgency, arbitration, latency/perfmon, and clean/idle status registers.

## State And Data Effects

The macros themselves have no state. They are numeric constants that shape MMIO read/modify/write operations elsewhere.

Hardware state represented by this chunk includes:

- Clock-gating mode and status state for UVD/SUVD sub-blocks and codec-specific engines.
- Interrupt routing, enable, pending status, and acknowledgement state for VCPU, system, and SUVD interrupt domains.
- Ring-buffer and indirect-buffer memory state, including base addresses, sizes, polling addresses, read/write pointer status, and swap settings.
- VCPU memory aperture state, cache/non-cache region sizing, VMID assignment, run/stall/reset/abort controls, trace state, and indirect register access.
- Decode parameter state for surfaces, picture dimensions, MPEG2 controls, buffer locations, scratch registers, and context IDs.
- Semaphore request/address/timeout state used for synchronization with firmware or memory clients.
- LMI memory-interface state including many 64-bit BARs split into low/high registers, coherency enables, MC/UMC urgency controls, request throttling, CRC controls, block resets, status clean bits, latency counters, and performance counters.

Because masks encode hardware field widths, they also define data constraints. Examples include 4-bit VMIDs, 21-bit cache/non-cache sizes, 24/21-bit split semaphore address components, 2-bit swap selectors, and full-width 32-bit data/BAR low/high fields.

## Dependencies

This header depends on the surrounding AMDGPU register-definition generation scheme:

- Register address macros are not defined in this chunk; this `_sh_mask.h` file must be paired with the corresponding register-offset header for actual MMIO addresses.
- Consumers normally use AMDGPU helper macros/functions such as register read/write wrappers, field set/get helpers, and ASIC-specific VCN initialization code. Those consumers are outside this range.
- The exact semantics of field values, not just positions, come from AMD hardware register specifications and driver code. This chunk only supplies bit positions and masks.
- The chunk relies on C preprocessor macro naming stability. Any generated-code consumer using token concatenation or explicit macro names depends on these exact register and field spellings.
- Address-block comments indicate generated provenance for `uvd_ecpudec`, `uvd_uvd_mpcdec`, `uvd_uvd_rbcdec`, and `uvd_lmi_adpdec`, but the address block definitions and base addresses are external.

## Risks And Invariants

- The range begins mid-register. `SAOE_SUVD_CGC_CTRL` shift definitions for earlier fields are above line 2278, while this chunk contains only its final shifts and all masks. A standalone interpretation would miss part of that register.
- Shift/mask pairs must remain consistent. A wrong shift or mask can silently program the wrong hardware bit, causing hangs, missed interrupts, broken firmware boot, memory corruption, or incorrect power state.
- Many enable/status/ack registers mirror the same field layout across domains. Driver code typically assumes that enable/status/ack masks match; generated drift between paired registers would break interrupt handling.
- Reset and clock-gating fields are high-risk because they affect live hardware blocks. Misusing `UVD_SOFT_RESET*`, `UVD_MMSCH_SOFT_RESET`, `UVD_VCPU_CNTL`, `UVD_MPC_CNTL`, `UVD_RBC_RB_CNTL`, or LMI reset fields can leave the VCN engine wedged.
- Ring-buffer and BAR fields carry DMA-visible addresses. Incorrect use of base low/high, size, swap, VMID, or coherency masks can direct firmware or hardware clients to the wrong memory.
- Several field names expose reserved or filler areas, such as `FILL_*` and `RFU`. Consumers should avoid treating reserved bits as stable controls unless validated by the hardware specification.
- Some fields are multi-bit counters or selectors rather than booleans. Code that treats masks like `*_CMD_MASK`, `*_INT_OVERRUN_MASK`, `*_PRB_TIMEOUT_VAL_MASK`, `*_CRC_SEL_MASK`, or latency/perfmon fields as single-bit flags would be incorrect.
- Many 64-bit addresses are split into independent low/high 32-bit registers. Callers must preserve ordering and atomicity requirements from the hardware programming sequence, which are not encoded by these macros.
- The macros use `L`-suffixed constants. On kernel-supported C targets this is normal, but consumers should still use unsigned-width-safe operations when composing 32-bit register values.

## Unresolved Cross-Chunk References

- The start of `SAOE_SUVD_CGC_CTRL` is before line 2278, so the complete set of its shift macros must be resolved from the previous chunk.
- `UVD_LMI_ADP_SWAP_CNTL` begins at line 4741, immediately after this range. This chunk ends before the LMI ADP swap-control masks and should not be treated as the end of the LMI ADP register block.
- Register offset/address definitions for every register named here are outside this chunk, likely in the paired VCN 4.0.5 offset header.
- The driver code that consumes these macros, including VCN firmware boot, ring setup, interrupt handling, power management, virtualization, reset, and LMI programming paths, is outside the requested range.
- Field value enumerations and required programming sequences are not present. This chunk identifies bit positions and widths, but not legal values, reset defaults, write-one-to-clear behavior, ordering requirements, or polling timeouts.
- The generated source of this header is not visible here. Any regeneration fixes must be made in the generator or register database, not inferred from this output slice alone.


### chunk_e7dc1aa40c6a_0003 lines 4741-7308

# Chunk Research: chunk_e7dc1aa40c6a_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 4741-7308

## Scope

This chunk is a middle slice of the generated VCN 4.0.5 register shift/mask header. It contains C preprocessor macros only: no structs, functions, enums, inline helpers, or executable statements.

The range starts inside the `uvd_lmi_adpdec` address block with LMI adapter swap, VMID, credit, prefetch, and reference-bar fields. It then covers complete or mostly complete register-field groups for JPEG decode, JPEG ring-buffer command handling, JPEG memory interface, common JPEG interrupts and clock gating, UVD power-gating/state registers, unified scheduler registers, and the beginning of the VCN MES/cprs64 block. The chunk ends at `VCN_MES_LOCAL_SCRATCH_APERTURE`; the next local scratch base fields and later cprs64/MES fields are outside this range.

The visible slice has 2,568 lines, 2,136 `#define` lines, 1,068 `__SHIFT` macros, and 1,092 `_MASK` macros. The count mismatch is expected in generated hardware headers because some comments/address-block markers are present and the requested range starts and ends mid-file.

## APIs And Data Defined

The exported API is a large set of field constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants with the matching VCN 4.0.5 offset header and AMD register update helpers to pack, extract, or test fields in MMIO register values.

Major visible groups are:

- LMI adapter and memory-interface fields: `UVD_LMI_ADP_SWAP_CNTL`, `UVD_LMI_RBC_RB_VMID`, `UVD_LMI_RBC_IB_VMID`, `UVD_LMI_MC_CREDITS`, indirect index/data, prefetch control, and reference luma 64-bit BAR low/high fields.
- JPEG decode front-end fields in `uvd_jpegnpdec`: request/error reset enable, ring-buffer base/read/write/size fields, picture size and chroma/output format fields, restart/error timer, interrupt enable/status bits, tier/component sampling and quantization fields, output-buffer control/pointers, pitch, GFX8/GFX10 tiling/address-mode fields, GP command/data, index/data, and scratch fields.
- JPEG RBC fields in `uvd_uvd_jrbc_dec`: ring-buffer write/read pointers, control, IB size/update, urgent control, reference data, conditional-read timers, soft reset, status, ring/IB buffer status, preempt command and fence data, ring size, and scratch.
- JPEG memory-interface fields in `uvd_uvd_jmi_dec`: urgent controls, encoder prefetch, JMI/LMI/JRBC/JPEG/EJPEG/scaler control, drop controls, memcheck clamping and safe addresses, VMIDs, latency counters, perfmon control/counts, clean-status flags, many 64-bit BAR low/high pairs for JPEG/JRBC/EJRBC/PEL/bitstream/scaler/fence paths, swap controls, atomic controls and atomic write bars, RAS controls, and JPEG2 decode prefetch.
- Common JPEG system fields in `uvd_uvd_jpeg_common_dec`: soft-reset status, system interrupt enable/status/ack bits, memcheck interrupt enable/status/ack bits, IOV active function id, master interrupt enable, IH control, and JRBBM arbitration.
- JPEG common SCLK fields in `uvd_uvd_jpeg_common_sclk_dec`: clock-gating gate/control/status, common/decoder/JPEG2/encoder CGC memory controls, second soft reset, and performance-bank configuration/event/count fields.
- UVD power-gating and shared VCN state in `uvd_uvd_pg_dec`: PGFSM config/status, power status, JPEG power status, MC space accounting, PG indirect index/data, harvesting, DPG LMA control/data/mask/pause, scratch registers, free counter, DPG VCPU cache bar/offset/VMID, register filter enable, PF status, VCPU error-detection ranges and fault metadata, MMSCH and atomic spaces, GFX8/GFX10 address config, general counters, clock deep-sleep controls, timestamp counter, feature flags, GPUIOV status, DLDO config/status, version, UMSCH controls, doorbell controls, AGDB controls/masks, ring-buffer enable/write-pointer controls, ring read/write pointers, and DPG LMA control 2.
- UMSCH/MES scheduler fields in `uvd_vcn_umsch_dec`: MES control, scheduler control, AGDB write pointers, mailboxes and responses, spare registers, UTCL1 control, MES busy status, ring base/size/pointers, master interrupt/IH/system interrupt enable/status/ack/source fields, IH context control, force controls, and MES reset control.
- Beginning of `uvd_vcn_cprs64dec`: MES program counter and interrupt-vector starts, `VCN_MES_CNTL`, pipe priority controls, priority registers for pipes 0-3, header dump, machine interrupt enable/interrupt/scratch/instruction pointer fields, RISC-V-like machine CSR low/high fields, cache operation controls, counters/timers/identity registers, data-cache base/op controls, compare timer fields, GP registers, data-memory indirect address/data, and local aperture/base/mask fields up to local scratch aperture.

## Control Flow

There is no direct runtime control flow in this chunk. It is generated compile-time data.

The usual consuming flow is:

1. VCN 4.0.5 code includes this shift/mask header together with the matching offset header.
2. Code reads an MMIO register value, modifies fields using the `MASK` and `SHIFT` constants, and writes the value back through AMDGPU register access helpers.
3. Status and interrupt paths read fields such as JPEG interrupt status, memcheck status, clean status, power status, UMSCH busy/status, or MES cache-operation completion bits to drive polling, interrupt acknowledgement, reset, preemption, and scheduling decisions.
4. Setup paths write fields such as VMIDs, BAR low/high values, ring-buffer pointers, doorbell routing, clock-gating controls, power-gating controls, address-mode/tiling configuration, and MES local aperture/base/mask controls.

Because all behavior is indirect, a wrong field constant does not alter this header's control flow; it alters the hardware control flow reached by consumers.

## State And Data Effects

This chunk defines no mutable software state. Its constants are used to manipulate hardware state in VCN/JPEG/UVD registers.

State represented by the visible fields includes:

- Memory-interface routing and byte-swap state for VCPU, command, instruction, database, prefetch, ring-buffer, and media paths.
- VMID selection for ring buffers, IBs, JPEG decode/encode, preemption, VCPU cache, and MES data-cache accesses.
- JPEG decode configuration: ring-buffer addresses and pointers, picture dimensions, chroma format, sampling factors, quantization table selection, output buffers, pitch, address mode, tiling, and command/index/data windows.
- Interrupt state: JPEG core interrupts, common JPEG system interrupts, memcheck interrupts, UMSCH system interrupts, master interrupt enable, IH routing/control, and ack/status fields.
- Error and reset state: JPEG soft-reset status, JRBC soft reset/status, RAS controls, memcheck clamping/safe-address controls, VCPU error-detection ranges and fault address/instruction data, and MES reset/control fields.
- Power and clock state: JPEG/UVD power status, PGFSM config/status, DPG pause/LMA controls, clock-gating gates/status/memory controls, clock deep-sleep controls, and DLDO config/status.
- Scheduler state: UMSCH/MES mailboxes, AGDB write pointers and masks, ring bases/sizes/pointers, doorbell controls, ring enable/write-pointer controls, busy flags, priorities, and MES machine/control registers.
- 64-bit address state split across low/high BAR macros. These fields must be programmed coherently as low/high pairs by consumers.

## Dependencies

- The matching offset header is expected to provide register addresses for the same register names. This file supplies only field positions and masks.
- Consumers depend on C preprocessor token names remaining exact. AMDGPU code commonly uses register-update macros that paste register and field tokens together, so spelling is part of the API.
- The fields are meaningful only with AMDGPU/VCN MMIO access helpers and the correct VCN 4.0.5 base-address tables selected for the ASIC.
- Interrupt-related fields depend on the larger AMDGPU interrupt handler/IH infrastructure. This chunk exposes enable/status/ack/data fields but not the handlers that interpret them.
- Ring-buffer and scheduler fields depend on surrounding VCN/JPEG firmware and command submission code. This chunk defines pointer, size, base, mailbox, doorbell, and priority fields but not command formats.
- Address, VMID, tiling, and cache-policy fields depend on GPU memory-management and VM setup code elsewhere in the driver.
- Power, reset, and clock-gating fields depend on the VCN power-management and clock-control paths that sequence hardware safely.

## Risks And Invariants

- Numeric field fidelity is the main invariant. Any mask or shift change can silently corrupt MMIO field programming while preserving compilation.
- Masks and shifts must agree. For example, single-bit enable/status fields use one-bit masks at the shifted position, while 64-bit BAR halves expose full 32-bit masks. A stale shift with a regenerated mask would be hard to catch by type checking.
- Low/high address pairs must be treated as paired halves. Many `*_64BIT_BAR_LOW` and `*_64BIT_BAR_HIGH` groups expose full `0xFFFFFFFFL` fields and are unsafe if only one half is updated.
- Interrupt enable/status/ack groups are intentionally parallel. Renaming or dropping one bit in only one of `*_EN`, `*_STATUS`, or `*_ACK` can break interrupt masking or acknowledgement.
- Repeated instance families are easy to confuse: JPEG versus JPEG2, JRBC versus EJRBC, decode versus encode swap controls, and `RB`, `RB1` through `RB4`, `UMSCH_RB`, and AGDB doorbell groups.
- The `VCN_MES_DC_OP_CNTL` group contains both `DEPRECATED` and misspelled `DEPRACATED` field names. The spelling appears in generated macro API and must not be normalized casually because consumers may reference the generated token.
- `UVD_PF_STATUS` is a dense status register with many separate status bits. Polling code must use exact masks because unrelated status bits share the same word.
- Many fields named `DATA`, `ADDR`, `MASK`, or `APERTURE` are generic within their register context. Automated documentation or wrappers must keep the register prefix to avoid ambiguous symbols.
- This chunk is not a standalone header slice. It starts after the file's include guard and prior address-block content, and it ends before the cprs64/MES address block and include guard close.

## Unresolved Cross-Chunk References

- The `uvd_lmi_adpdec` block begins before line 4741. Earlier LMI status/perfmon and other adapter fields are outside this chunk.
- The `uvd_vcn_cprs64dec` block continues after line 7308 with local scratch base fields, performance, interrupt-data, and later MES/cprs64 definitions.
- The next address block, `uvd_vcn_hypdec`, begins after this range and is not covered here.
- The matching VCN 4.0.5 offset header is outside this chunk, so absolute register offsets and base-index selections cannot be validated here.
- Driver code that sequences JPEG ring setup, preemption, memory-interface programming, clock/power gating, UMSCH scheduling, MES reset, and interrupt processing is outside this generated header slice.
- The generator database for VCN 4.0.5 is not visible. The source of naming quirks, reserved/deprecated fields, and repeated low/high/address-mode patterns remains external.


### chunk_56cd3a1e741c_0004 lines 7309-8614

# Chunk Research: chunk_56cd3a1e741c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 7309-8614

## Scope

This chunk is the final slice of the generated AMD VCN 4.0.5 register shift/mask header. It contains only preprocessor constants and address-block comments; there are no C functions, structs, enums, includes, or executable statements in this range.

The range starts at `VCN_MES_LOCAL_SCRATCH_BASE_LO` and ends with the file's closing `#endif`. It includes 1,021 `#define` lines and covers several VCN/UVD address blocks: a preceding VCN MES register tail, `uvd_vcn_hypdec`, `uvd_slmi_adpdec`, `uvdctxind`, `uvd_pg_indirect`, `ecpu_indirect`, and `lmi_adp_indirect`.

## APIs And Macro Surface

The exported API is the standard generated AMD register-field convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Callers use these macros with companion register-offset headers and AMDGPU MMIO helpers to encode, clear, read, and test fields in 32-bit VCN/UVD hardware registers. The field definitions in this chunk cover:

- VCN MES scratch, performance counter, pending interrupt, program-counter high bits, interrupt data payloads 16-31, and DC aperture base/mask/control registers for apertures 0-15.
- `uvd_vcn_hypdec` instruction/data cache base, memory instruction/data base and bound registers, and VMID/cache-policy/execute-disable control fields.
- `uvd_slmi_adpdec` MMSCH non-cacheable 64-bit BARs for NC0-NC7, per-NC VMIDs, MMSCH LMI control, MMSCH LMI status, active PF/VF selection, and UMSCH LMI clean status.
- `uvdctxind` clock-gating memory light-sleep/deep-sleep/shut-down controls, dynamic clock ramp control, software scratch registers 00-15, interrupt-handler/semaphore control, and row-preemption feature control.
- `uvd_pg_indirect` general performance counter target/status/control fields.
- `ecpu_indirect` VCPU cache-miss counter, cache-miss address/count/control, and VCPU external 40-bit addressing mode fields.
- `lmi_adp_indirect` LMI CRC registers, UVD read/write byte-swap controls, internal VMID packing registers, cache/arbiter/burst/write-combine/isoc controls, clean/drop status, 40-bit and 64-bit BAR slices, memory-interface swap/coherency controls, memory-controller latency monitor/config registers, and memcheck interrupt status/acknowledge fields.

## Control Flow

There is no direct software control flow in this header chunk. Its macros influence hardware control flow indirectly when driver code builds register values for initialization, context setup, diagnostics, power management, interrupt handling, and memory-client routing.

Important sequencing implied by the visible fields includes:

- MES apertures are programmed as base/mask/control triples. The control register carries VMID and bypass-mode bits, so address windows must be paired with the intended translation/bypass state.
- Hypdec instruction/data cache and memory base/bound fields split addresses across low/high registers, requiring ordered multi-register programming by consumers.
- MMSCH/UMSCH LMI control and status fields expose read/write enables, drop controls, clean bits, coherency, swap policy, VMID ownership, and unsupported AXI access interrupts; callers must poll or acknowledge status according to hardware sequencing outside this chunk.
- Clock-gating memory controls expose per-block light sleep, deep sleep, and shut-down enable bits, plus set/clear delays. These fields are usually updated as part of power-gating or clock-gating transitions rather than arbitrary writes.
- Performance counter controls provide clear/start/countup bits and target/status low/high registers; software must clear, configure, start, read, and stop in a stable sequence.
- Memcheck status and ack registers mirror error channels. Software reads `*_INT_STAT` bits and writes corresponding `*_INT_ACK` bits to clear or acknowledge errors.

## State Modeled By The Macros

The chunk models hardware register state, not software-owned state.

Major state categories:

- Addressing and memory windows: local scratch base high/low halves, MES DC aperture base/mask/control fields, hypdec instruction/data base and bound registers, MMSCH NC BARs, VCPU NC BARs, MIF BSP/BSD/ref/GPGPU/current/chroma/DBW BARs, atomic-user write BARs, prefetch BARs, and 40-bit/64-bit extension-mode fields.
- VMID assignment: packed four-bit VMID fields for MES apertures, MMSCH NC0-NC7, UVD LMI internal clients, MIF clients, BSP/BSD channels, privacy/image-paste channels, VCPU NC windows, and MIF general read/write clients.
- Cache and memory behavior: instruction/data cache enables and flushes, VCPU cache-miss collection and counters, read/write burst sizing, write-combine timers and maxima, read-combine state, cache coherency disable/clean-select bits, swap/endian policy, privileged/transaction/urgent flags, and drop controls.
- Power and clock gating: `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`, and `UVD_CGC_CTRL2` fields for per-subblock memory low-power modes and dynamic clock ramping.
- Diagnostics and counters: software scratch registers, LMI CRC registers, general performance counters, memory-controller latency histogram/config registers, and cache-miss counters/address captures.
- Interrupt/error state: MES pending interrupt and interrupt data registers, MMSCH LMI unsupported access status, IH/semaphore clean/stall controls, and memcheck system/VCPU interrupt status and acknowledgement bits for low/high boundary violations on clients such as CM, DB, MIF, IDCT, MPC, LBSI, RBC, BSP, SCLR, PREF, and related clients.

## Dependencies

This chunk is useful only with surrounding generated AMD ASIC headers and driver code:

- Register address/offset macros are not defined here; they live in companion VCN 4.0.5 offset headers.
- Hardware access helpers and register-composition utilities are outside this header, typically in AMDGPU/DRM driver code.
- The source file's header guard and the earlier VCN register families are outside or before this chunk; this slice only closes the guard at line 8614.
- Legal enum values and hardware reset defaults are not provided. For fields such as cache policy, swap modes, VMID selection, transaction type, latency monitor input selection, bypass mode, and performance-counter event selection, callers need hardware documentation or higher-level driver conventions.
- Sibling ASIC headers may define similar register names with different masks or field availability. Consumers must include the VCN 4.0.5 version matching the active ASIC generation.

## Risks And Invariants

- Manual edits are high risk. A wrong mask or shift can silently program the wrong MMIO bits, breaking address translation, cache control, power gating, interrupt acknowledgement, or memory-client isolation.
- Many fields encode split addresses or packed four-bit VMIDs. Callers must mask/range-check values before shifting; this header does not validate field width.
- Several visible registers expose only `__SHIFT` macros in this chunk, without matching `_MASK` macros nearby. Examples include `UVD_GPCNT*` target/status registers, many `ecpu_indirect` cache-miss fields, some `lmi_adp_indirect` BAR and control fields, and latency monitor fields. This appears generated, but consumers expecting every shift to have a mask must handle absent masks.
- High-bit masks such as `0x80000000L` appear in interrupt and PF/VF fields. Register values should be treated as unsigned 32-bit values to avoid signedness-sensitive arithmetic.
- Memcheck status and ack families are similar but not identical: system interrupt BSP2/BSP3/SCLR/PREF bits occupy high positions starting at bit 22, while VCPU interrupt variants use lower positions starting at bit 18. Copying one family's masks into the other would acknowledge or report the wrong error source.
- Repeated indexed register groups must stay aligned: MES DC aperture 0-15 triples, MMSCH NC0-NC7 BARs and VMIDs, software scratch 00-15, LMI CRC0-15, VCPU NC2-NC7 BARs, atomic user0-user3 BARs, and memcheck status/ack pairs.
- Fields named with `MASK` as a semantic word would generate `*_MASK_MASK` style names in other parts of the file; this chunk mainly uses ordinary `_MASK` suffixes, but downstream tooling should preserve generated names rather than normalizing them.

## Unresolved Cross-Chunk References

- Lines before 7309 contain the beginning of this header, the guard, and earlier VCN/UVD register families needed for a complete per-file report.
- The chunk starts in the later part of the VCN MES section; preceding MES base, control, interrupt, and scratch definitions are outside this range.
- Register offsets, block-instance address maps, and hardware programming sequences are not visible in this mask header.
- Higher-level AMDGPU VCN code that consumes these macros for firmware setup, ring/MES initialization, VMID assignment, cache control, power management, performance counters, and interrupt handling is outside this chunk.
- Hardware documentation is needed to resolve legal values, side effects, reset defaults, write-one-to-clear behavior, and ordering constraints for the registers represented here.

