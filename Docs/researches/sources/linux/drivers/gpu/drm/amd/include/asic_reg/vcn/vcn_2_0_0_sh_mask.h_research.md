# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_211e8d3a5426_0001: lines 1-2537
- chunk_c80b93afe041_0002: lines 2538-3815

## Synthesized Findings

### chunk_211e8d3a5426_0001 lines 1-2537

# Chunk Research: chunk_211e8d3a5426_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h`
Line range: 1-2537

## Scope and Role

This chunk is the opening 2,537 lines of the generated AMD VCN 2.0.0 shift/mask register-field header. It starts with the copyright/license block and include guard, then defines C preprocessor constants for bit shifts and masks for VCN/MMSCH/JPEG/UVD registers. It contains no functions, types, storage, or executable control flow; its API surface is the macro namespace consumed by VCN 2.0 and JPEG 2.0 driver code when composing, masking, polling, and decoding MMIO register values.

The chunk covers complete address-block sections for `uvd0_mmsch_dec`, `uvd0_jpegnpdec`, `uvd0_uvd_jpeg_enc_dec`, `uvd0_uvd_jpeg_enc_sclk_dec`, `uvd0_uvd_jrbc_dec`, `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_jmi_dec`, `uvd0_uvd_jpeg_common_dec`, `uvd0_uvd_jpeg_common_sclk_dec`, and `uvd0_uvd_pg_dec`. It then enters `uvd0_uvddec` and stops in the middle of `UVD_LMI_SWAP_CNTL`, so the chunk is not a complete view of either the header or the final UVD decoder register group.

## Visible Macro API

- The public API pattern is `<REGISTER>__<FIELD>__SHIFT` plus `<REGISTER>__<FIELD>_MASK`. Callers combine these with raw shifts, bitwise masking, `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32*`, `RREG32*`, and `SOC15_WAIT_ON_RREG`.
- `MMSCH_*` macros describe the multimedia scheduler register fields for microcode/SRAM access, control/reset, interrupt state and ack, VF context and GPCOM addresses, VF mailboxes, non-cache windows, scratch registers, GPU IOV command blocks, VFID FIFOs, NACK status, and VM busy status.
- `UVD_JPEG_*`, `JPEG_DEC_*`, and `UVD_JPEG_ENC_*` macros describe JPEG decode and encode control planes: request enables, interrupt enables/status bits, ring buffer base/read/write/size fields, pitch fields, GFX8/GFX10 tiling/address config, GPCOM command/data registers, soft reset, encoder status, encoder luma/chroma bases, and encoder CGC/reset fields.
- `UVD_JRBC_*` and `UVD_JRBC_ENC_*` macros define JPEG ring-buffer-controller fields for decoder and encoder rings. These include RB write/read pointers, fetch disable/update controls, pre-write timers, IB sizes, urgent priority, conditional read timers, status/error/preempt/trap/interrupt bits, buffer-valid status, preemption commands, preemption fence data, RB size, and scratch registers.
- `UVD_JMI_*` and `UVD_LMI_*` macros in the JMI section define memory-interface arbitration, burst, swap, VMID, and 64-bit BAR fields for JPEG/JRBC/EJPEG paths. Many BAR registers are full-width low/high halves with `BITS_31_0` and `BITS_63_32` masks.
- JPEG common macros define JPEG soft-reset status, system interrupt enable/status/ack, master interrupt enable, interrupt handler control, JRBBM arbitration, clock-gating gate/control/status, memory clock-gating controls, performance bank config/event selectors/counts, and secondary soft reset.
- UVD power-gating macros define PGFSM config/status fields for UVD subblocks, UVD/JPEG power status, indirect PG index/data access, harvesting disable bits, dynamic power-gating LMA controls, DPG pause request/ack bits, scratch registers, VCPU cache BAR/offset/VMID fields, page-fault status/clear bits, DPG clock report, GFX8/GFX10 address config, general-purpose counters, and timestamp counter halves.
- The visible `uvd0_uvddec` macros cover semaphore control, ring 3 pointers/base/size, ring arbitration, LMI latency/perf counters, second soft reset, context index/data, extensive UVD clock-gating gate/status/control fields, UDEC status, VCPU interrupt routing, GP scratch registers, VCPU cache VMID, LMI control/status/VM/urgent/perfmon fields, and the beginning of LMI byte-swap control.

## Register Groups and State Modeled

- Scheduler and virtualization state: `MMSCH_CTL`, `MMSCH_CNTL`, `MMSCH_INTR*`, `MMSCH_VF_*`, `MMSCH_GPUIOV_*`, `MMSCH_VFID_FIFO_*`, `MMSCH_NACK_STATUS`, and `MMSCH_VM_BUSY_STATUS_*` model scheduler firmware access, VF/PF active function state, context placement, mailbox exchange, command execution, VM busy reporting, and interrupt/error state.
- JPEG decode/encode pipeline state: JPEG decode and encode registers model active requests, error reset, Huffman speed, surfaces, tiling, address mode, GPCOM command/data payloads, soft reset, ring control, status/error flags, and preempt fences.
- Memory interface state: JMI/LMI fields model arbitration stalls, urgent hints, read/write burst sizes, endian/byte-swap routing, VMID assignment for ring/IB/JPEG/encoder accesses, 64-bit BAR programming, coherency controls, outstanding request throttling, and clean/idle status polling.
- Clock/power/reset state: UVD and JPEG power macros model static/dynamic power-gating requests, status polling, tile-off indication, dynamic power-gating pause handshakes, DPG LMA programming, harvested block disable bits, soft-reset status, clock-gating enable/mode/status bits, and VCPU clock reporting.
- Ring and interrupt state: JRBC, encoder JRBC, and visible UVD decoder registers expose ring pointer/state fields, trap/error/preempt completion bits, system interrupt enable/status/ack fields, VCPU interrupt enable/ack fields, and master interrupt enables.
- Address/configuration state: GFX8/GFX10 address config, JPEG tiling-surface fields, VCPU cache/non-cache BARs, ring/IB BARs, and VMID fields are used to map GPU memory surfaces and firmware-visible buffers into the correct memory-hub address space.

## Control Flow Implied by the Macros

The header itself has no runtime control flow, but it encodes the bit-level protocol used by driver control paths:

- Initialization code writes BAR low/high pairs, cache offsets/sizes, VMIDs, GFX address config, LMI control, clock-gating control, interrupt enables, ring buffer base/size/read/write pointers, and ring control bits. The field macros define which bit slices those writes affect.
- Power-gating transitions write `UVD_PGFSM_CONFIG` or `UVD_POWER_STATUS`/`UVD_JPEG_POWER_STATUS`, then poll `UVD_PGFSM_STATUS` or power-status masks until subblocks report the requested state.
- Dynamic power-gating pause flows set request bits such as `UVD_DPG_PAUSE__NJ_PAUSE_DPG_REQ_MASK` or JPEG pause request bits, wait for the matching ack bits, update ring state while power-up is stalled, then clear the request.
- Ring submission and fence paths use JRBC/UVD ring pointer and status masks to write WPTRs, read RPTRs, detect job completion, enable/ack interrupts, detect illegal command/timeouts, and issue preemption fence commands.
- Reset and clock-gating flows use soft-reset fields, reset-status fields, CGC gate/control/status fields, and LMI clean-status fields to quiesce blocks before disabling clocks or resetting hardware.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_offset.h`, which provides the matching register addresses and base-index constants. The shift/mask macros are only meaningful when used with the correct offset header for the same ASIC register version.
- Direct consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_0.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.c`, both of which include `vcn_2_0_0_offset.h` and this mask header.
- `vcn_v2_0.c` uses visible chunk macros for VCN power gating (`UVD_PGFSM_CONFIG`, `UVD_PGFSM_STATUS`, `UVD_POWER_STATUS`), DPG pause (`UVD_DPG_PAUSE`), clock gating (`UVD_CGC_GATE`, `UVD_CGC_CTRL`), LMI setup/status (`UVD_LMI_CTRL`, `UVD_LMI_CTRL2`, `UVD_LMI_STATUS`, `UVD_LMI_SWAP_CNTL`), ring programming, interrupts, and cache/address config.
- `jpeg_v2_0.c` uses visible chunk macros for JPEG power gating (`UVD_JPEG_POWER_STATUS`, `UVD_PGFSM_CONFIG`, `UVD_PGFSM_STATUS`), JMI reset (`UVD_JMI_CNTL`), JRBC ring setup/status (`UVD_JRBC_*`), JPEG register dumps, and JPEG job completion polling.
- The macros assume the SOC15 AMDGPU register access layer: `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, `SOC15_WAIT_ON_RREG`, and packet emission helpers that write indirect register offsets.
- `REG_SET_FIELD`/`REG_GET_FIELD` depend on the exact `__SHIFT` and `_MASK` macro naming convention. Renaming or partially regenerating fields can break compile-time macro expansion even when numeric values are unchanged.
- Many fields encode hardware-defined protocols rather than software-owned data. Correctness depends on AMD register specifications and firmware behavior for VCN 2.0.0, not on local type checking.

## Risks and Invariants

- Numeric correctness is the central invariant. A one-bit error in a shift or mask can redirect writes to unrelated hardware fields, causing hangs, missed interrupts, broken ring pointers, failed power transitions, or memory corruption through bad BAR/VMID/coherency programming.
- The header is generated-style data and has no validation logic. Callers can shift values wider than the field, write reserved bits, combine masks from the wrong ASIC version, or use a VCN register under the JPEG aperture without compiler diagnostics.
- Full-register masks such as `0xFFFFFFFFL` use a long integer suffix. On the kernel's supported C environments this is normal for register headers, but cross-tooling or static analyzers must treat these as 32-bit register masks rather than signed semantic values.
- Several field names preserve hardware/source typos, for example `FUNCTINO_ID` and `NEXT_FUNCTINO_ID` in `MMSCH_GPUIOV_CMD_CONTROL_*`. Fixing spelling in this generated API would break users that reference the existing macro names.
- Some fields represent write-one-to-clear or request/ack semantics (`*_ACK`, `*_CLEAR`, interrupt ack, page-fault clear, DPG pause ack). Treating all masks as plain read/write bitfields is unsafe.
- Many BAR fields are split into low/high 32-bit halves and must be programmed in correct order with aligned addresses. The masks do not express alignment requirements beyond low-bit omissions in some address fields.
- The chunk contains repeated decoder/encoder or instance-indexed macro families. Mechanical edits risk changing one instance but not its sibling, for example JRBC vs JRBC_ENC, GPUIOV block 0/1/2, or IP status block 0/1/2.
- Line 2537 splits `UVD_LMI_SWAP_CNTL`: this chunk includes all shift definitions and masks through `RB_WR_MC_SWAP_MASK`, but the final `RE_MC_SWAP_MASK` and `MP_MC_SWAP_MASK` are in the next lines. Any chunk-local summary of that register is incomplete.
- `uvd0_uvddec` is only partially visible. Consumers using UVD decoder fields after `UVD_LMI_SWAP_CNTL` depend on later chunks of the same header.
- Some visible use sites in `vcn_v2_0.c` compose values with raw shifts and masks instead of always using `REG_SET_FIELD`; those paths are especially sensitive to field width and reserved-bit changes.

## Unresolved Cross-Chunk References

- Lines after 2537 continue `UVD_LMI_SWAP_CNTL` with the remaining masks, then define additional UVD decoder register fields. The complete decoder register surface requires the next chunk.
- The include guard is opened in this chunk but closed after the requested range, so the full preprocessor structure continues later.
- Address offsets for every register named here are external to this chunk in `vcn_2_0_0_offset.h`. This chunk only supplies bit positions and masks, not the MMIO addresses.
- Higher-level semantics for register programming live in `vcn_v2_0.c`, `jpeg_v2_0.c`, common AMDGPU ring/power/firmware helpers, and firmware-defined GPCOM/MMSCH protocols. This header does not explain legal programming sequences or timing requirements.
- Macros used by visible consumers but not visible in this chunk, such as later UVD decoder fields or other VCN 2.0 masks beyond line 2537, must be researched in subsequent chunks before producing a complete per-file report.


### chunk_c80b93afe041_0002 lines 2538-3815

# Chunk Research: chunk_c80b93afe041_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h`  
Line range: 2538-3815

## Scope

This chunk is the tail of the VCN 2.0.0 shift/mask register-field header. It contains preprocessor constants only: no functions, structs, inline helpers, storage definitions, or executable control flow. The exported API is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for UVD/VCN hardware registers consumed by AMDGPU VCN driver code.

The chunk starts mid-register with the final `UVD_LMI_SWAP_CNTL` memory-controller swap masks, continues through multiple decode, VCPU, ring-buffer, semaphore, context, clock-gating, DMA, encode, scratch, and LMI/MMSCH register groups, and ends the header guard at line 3815.

## API Surface

The API pattern is consistent:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit offset for a hardware field.
- `REGISTER__FIELD_MASK` gives the field mask already positioned in the 32-bit register value.
- Register groups are introduced by comments such as `//UVD_VCPU_CNTL` or `//UVD_SUVD_CGC_STATUS`; the comments are not compiled but serve as generated grouping metadata.
- All masks in this chunk are 32-bit constants with an `L` suffix. Some fields cover full 32-bit payloads, for example data, CRC, scratch, BAR low/high halves, and generic command payload registers.

Major exported register families visible in this range:

- Memory swap/addressing and general decode: `UVD_LMI_SWAP_CNTL`, `UVD_UDEC_ADR`, `UVD_MP_SWAP_CNTL`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0/1`.
- MPC and cache/performance controls: `UVD_MPC_*`, `UVD_MPC_SET_*`, luma/chroma search/hit counters, pitch, mux, ALU, perf latency counters.
- VCPU memory windows and execution controls: `UVD_VCPU_CACHE_OFFSET0..8`, `UVD_VCPU_CACHE_SIZE0..8`, `UVD_VCPU_NONCACHE_OFFSET0/1`, `UVD_VCPU_NONCACHE_SIZE0/1`, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE`, `UVD_VCPU_TRCE_RD`.
- Reset/status/job/ring-buffer controls: `UVD_SOFT_RESET`, `UVD_STATUS`, `UVD_JOB_START`, `UVD_JOB_DONE`, `UVD_RBC_*`, `UVD_RB_*`, and output/ring variants such as `UVD_RB_*2`, `UVD_RB_*4`, `UVD_OUT_RB_*`.
- Semaphore and context-save/restore control: `UVD_SEMA_*`, `UVD_CXW_*`, `UVD_STOP_CONTEXT`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_CBUF_ID`.
- Clock gating and power/status controls for sub-UVD blocks: `UVD_ENGINE_CNTL`, `UVD_SUVD_CGC_GATE`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_CTRL`.
- Memory BAR and VMID controls: VCPU cache BAR low/high pairs, VCPU non-cache BAR low/high pairs, RBC IB/RB 64-bit BAR pairs, MMSCH non-cache BAR pairs `NC0..NC7`, `UVD_LMI_MMSCH_NC_VMID`, `UVD_LMI_MMSCH_CTRL`, and `UVD_LMI_ARB_CTRL2`.
- DMA/encode diagnostics and scratch registers: `MDM_DMA_*`, `MDM_ENC_PIPE_BUSY`, `MDM_WIG_PIPE_BUSY`, `UVD_ENC_PIPE_BUSY`, `UVD_ENC_REG_INDEX/DATA`, `UVD_VERSION`, `UVD_GP_SCRATCH8..23`, `UVD_SCRATCH_NP`, `UVD_NO_OP`.

## Control Flow

There is no runtime control flow in this chunk. Control flow exists in external AMDGPU/DRM code that includes this header and uses the constants to compose register writes or decode register reads.

The implied hardware operation flow represented by these fields is:

- Configure address translation, VMID, and LMI memory apertures through cache/non-cache offsets, BAR low/high halves, VMID selectors, swap fields, and memory coherency/VM flags.
- Start and monitor VCPU and UVD engine execution through `UVD_VCPU_CNTL`, `UVD_ENGINE_CNTL`, job start/done bits, and global status bits.
- Manage ring-buffer traffic through RBC/RB base, size, read pointer, write pointer, polling, and buffer status fields.
- Handle semaphores and context save/restore using `UVD_SEMA_*` timeout/control fields and `UVD_CXW_*` event, scan, shift, and save-area fields.
- Monitor or gate sub-blocks through reset, busy, and clock-gating status fields, including SUVD clock-gating gate/status/control registers and encode/MDM busy registers.

The file layout itself has generated ordering rather than branch structure. A visible address-block transition appears at line 3144 (`uvd0_uvdnpdec`), and another at line 3710 (`uvd0_uvdnp2dec`), indicating that subsequent register-field macros belong to different generated address blocks.

## State Model

All state described here is hardware MMIO register state; the header does not allocate or mutate software state.

Important state categories exposed by the macros:

- VCPU execution state: `UVD_VCPU_CNTL` includes error IRQ bits, soft reset controls, abort request, clock/trace enable, timeout disable, SUVD enable, PRB timeout value, and feature/offload bits.
- Reset state: `UVD_SOFT_RESET` exposes per-block reset request bits for RBC, LBSI, LMI, VCPU, UDEC, CSM, CXW, TAP, MPC, EFC, IH, MPRD, IDCT, LMI_UMC, SPH, MIF, LCM, SUVD plus reset-status bits for VCLK/DCLK domains.
- Ring-buffer state: `UVD_RBC_RB_CNTL`, `UVD_RBC_RB_RPTR`, `UVD_RBC_RB_WPTR`, `UVD_RBC_WPTR_STATUS`, `UVD_RBC_BUF_STATUS`, and `UVD_RBC_IB_SIZE_UPDATE` expose buffer sizing, fetch/update behavior, pointer positions, poll behavior, and valid/read/write address windows.
- Semaphore state: `UVD_SEMA_TIMEOUT_STATUS` has wait-incomplete, wait-fault, signal-incomplete, and clear bits; three timeout-control registers carry enable, count, and resend timer fields.
- Context state: `UVD_CXW_*` fields describe context-write enable, scan enable, start/finished indicators, save area address/size, interrupt enables, event occurrence bits, scan area offset, restore/save flags, and shift count.
- Clock-gating state: `UVD_SUVD_CGC_GATE` gates many codec sub-blocks and codec-specific variants; `UVD_SUVD_CGC_STATUS` reports clock status for matching VCLK/DCLK domains; `UVD_SUVD_CGC_CTRL` controls mode bits.
- Encode/DMA busy state: `MDM_DMA_STATUS`, `MDM_ENC_PIPE_BUSY`, `MDM_WIG_PIPE_BUSY`, and `UVD_ENC_PIPE_BUSY` expose busy flags for encode, entropy, motion/data-management, memory-interface, BSP/BSD, EFC, and WIG/LCM pipelines.
- Memory aperture state: BAR high/low and offset/size registers split 64-bit addresses and memory-window sizing across 32-bit fields. VMID fields are packed as 4-bit selectors.

## Dependencies

This header depends only on C preprocessor inclusion. Its semantic dependencies are external:

- Register address definitions are expected to live in the paired VCN 2.0.0 offset header, commonly named like `vcn_2_0_0_offset.h`; this chunk provides field shifts/masks but not register MMIO addresses.
- AMDGPU register access helpers outside this file are expected to use these constants with read/modify/write operations, field extractors, or direct register-value construction.
- The correctness of every constant depends on the generated ASIC register specification for VCN 2.0.0. There is no in-file validation tying masks to field widths beyond the naming convention.
- Address-block comments (`uvd0_uvdnpdec`, `uvd0_uvdnp2dec`) imply generated register-space segmentation that must line up with offset definitions in other chunks/files.

## Risks

- A wrong shift or mask silently corrupts hardware register programming. Because this file is compile-time data, such errors may only appear as firmware boot failures, hangs, reset failures, broken decode/encode, or power-management instability.
- Many controls are safety-sensitive for hardware sequencing: reset, clock gating, VCPU timeout, abort, ring fetch/update, semaphore timeout, and memory VMID/BAR fields can affect liveness and memory isolation.
- Multiple similarly named ring registers exist (`UVD_RB_*`, `UVD_RB_*2`, `UVD_RB_*4`, `UVD_OUT_RB_*`, `UVD_RBC_RB_*`). Consumers must use the variant matching the intended ring or engine path.
- Several full-width masks (`0xFFFFFFFFL`) expose raw data payloads. Callers need to ensure values have already been validated or aligned before writing to BAR, command, scratch, CRC, context, and no-op/data registers.
- BAR and base address low fields often start at bit 6 or bit 4, implying alignment requirements. Passing an unaligned address into code that simply masks/shifts may discard low bits.
- The chunk ends the header guard. If merged with adjacent chunks incorrectly, trailing definitions or the guard boundary could be lost or duplicated.

## Unresolved Cross-Chunk References

- Lines 2538-2539 are the end of `UVD_LMI_SWAP_CNTL`; the earlier fields for that register are in the previous chunk.
- Register address macros corresponding to these field masks are outside this chunk and likely outside this file in a paired offset header.
- Earlier VCN/UVD register groups and the opening include guard are in previous chunks; this chunk only shows the final `#endif`.
- Some field names require hardware context not present here, such as `CXW`, `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `MMSCH`, `WIG`, `BSP`, and `BSD`; their operational meaning must be reconciled with driver call sites or AMD register documentation.
- Address-block ordering before `uvd0_uvdnpdec` and after `uvd0_uvdnp2dec` should be checked during per-file merge to preserve the generated register-map boundaries across chunks.

