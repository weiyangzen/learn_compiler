# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_offset.h

## Purpose

This header is a generated-style AMDGPU register offset map for the VCN 3.0.0 video block. It publishes symbolic C preprocessor constants for memory-mapped VCN/UVD/JPEG/MMSCH register offsets and for a small indirect `uvdctxind` register space.

The file contains no executable logic. Its role is to let driver code refer to hardware registers by stable names instead of raw numeric offsets. The address-block comments identify the hardware regions covered by the map, including MMSCH scheduling, JPEG decode/encode paths, JRBC/JMI/RBC command paths, power-gating and clock-gating control, VCPU/cache registers, MPC registers, and LMI/ADP memory-interface registers.

## Important APIs/Data Structures

The exposed interface is entirely macro based and guarded by `_vcn_3_0_0_OFFSET_HEADER`.

- `mm*` macros define MMIO register offsets. This file contains 713 non-`_BASE_IDX` `mm*` offset macros.
- Every `mm*` offset macro has a matching `<name>_BASE_IDX` macro, for 713 `_BASE_IDX` macros total.
- `_BASE_IDX` values are split between two register-base slots: 302 macros use base index `0`, and 411 macros use base index `1`.
- `ix*` macros define 31 indirect `uvdctxind` register indices. These do not have `_BASE_IDX` companions in this file.
- The first MMIO block is `uvd0_mmsch_dec` at documented base address `0x1e000`; the final MMIO block before indirect indices is `uvd0_lmi_adpdec` at documented base address `0x20870`.

The major register groups are:

- `mmMMSCH_*`: microcode upload/data, SRAM offsets, interrupts, VF/VMID context and mailbox registers, GPU IOV scheduling/status registers, scratch registers, VFID FIFO state, NACK state, and VM busy state.
- `mmUVD_JPEG_*` and `mmUVD_JPEG_ENC_*`: JPEG decode and encode ring buffers, control/status, interrupt, tier, scratch, VMID, writeback, indirect, and soft-reset registers.
- `mmUVD_JRBC_*` and `mmUVD_JRBC_ENC_*`: JPEG ring-buffer command registers for decode and encode paths, including write/read pointers, IB pointers, control/status, command words, and scratch registers.
- `mmUVD_JADP_*`, `mmUVD_JMI_*`, and `mmUVD_JPEG_DEC*_*`: JPEG adapter and memory-interface registers covering MCIF urgent/stall behavior, ring-buffer base/size, write/read pointers, interrupt control, direct-SRAM access, power/status, and prefetch controls.
- `mmJPEG_*` and `mmJRBBM_*`: common JPEG reset, status, clock-gating, performance, and arbitration registers.
- `mmUVD_PGFSM_*`, `mmUVD_CGC_*`, `mmUVD_SUVD_CGC_*`, and related `mmUVD_*_STATUS`: VCN power-gating, clock-gating, memory power state, fuse, and GPU IOV status registers.
- `mmUVD_STATUS`, `mmUVD_SEMA_*`, `mmUVD_*_INT*`, `mmUVD_CONTEXT_ID*`, and `mmUVD_SUVD_*`: decode-engine status, semaphore, interrupt, timeout, context, reset, and sub-block control registers.
- `mmUVD_VCPU_*`: VCPU cache offset/size/address, cache control, control/status, reset, and indirect access registers.
- `mmUVD_MP*` and `mmUVD_MPC_*`: multipipe/MPC swap, color-space, CRC, control, status, and indirect access registers.
- `mmUVD_RBC_*`: ring-buffer controller IB, read/write pointer, ring base/size, status, control, doorbell, command, context status, and swap-control registers.
- `mmUVD_LMI_*`: local memory interface and adapter registers, including many paired low/high 64-bit BAR definitions for video, JPEG, scaler, cache, non-cache, privacy, image-paste, MMSCH, and reference surfaces.
- `ixUVD_*`: indirect context/control indices for clock-gating memory control, software scratch registers, memory-check interrupt state, and IH semaphore control.

## Control Flow

There is no runtime control flow in the header. The only syntactic flow is preprocessor visibility:

1. The include guard prevents duplicate macro definitions.
2. Address-block comments group register constants by hardware block and documented base address.
3. Consumers include the header and use the `mm*` or `ix*` names in register-access code outside this file.
4. For MMIO accesses, consumers pair an offset macro with its `_BASE_IDX` macro so the register-access layer can choose the correct base/aperture.

The logical layout follows hardware address blocks rather than a procedure. The block order and non-`_BASE_IDX` macro counts are:

- `uvd0_mmsch_dec`: 92 offsets, from `mmMMSCH_UCODE_ADDR` to `mmMMSCH_VM_BUSY_STATUS_2`.
- `uvd0_jpegnpdec`: 33 offsets, from `mmUVD_JPEG_CNTL` to `mmUVD_JPEG_DEC_SOFT_RST`.
- `uvd0_uvd_jpeg_enc_sclk_dec`: 23 offsets, from `mmUVD_JPEG_ENC_SPS_INFO` to `mmUVD_JPEG_ENC_SOFT_RST`.
- `uvd0_uvd_jrbc_dec`: 19 offsets, from `mmUVD_JRBC_RB_WPTR` to `mmUVD_JRBC_SCRATCH0`.
- `uvd0_uvd_jrbc_enc_dec`: 19 offsets, from `mmUVD_JRBC_ENC_RB_WPTR` to `mmUVD_JRBC_ENC_SCRATCH0`.
- `uvd0_uvd_jmi_dec`: 91 offsets, from `mmUVD_JADP_MCIF_URGENT_CTRL` to `mmUVD_JPEG_DEC2_PF_CTRL`.
- `uvd0_uvd_jpeg_common_dec`: 11 offsets, from `mmJPEG_SOFT_RESET_STATUS` to `mmJRBBM_ARB_CTRL`.
- `uvd0_uvd_jpeg_common_sclk_dec`: 14 offsets, from `mmJPEG_CGC_GATE` to `mmJPEG_PERF_BANK_COUNT3`.
- `uvd0_uvd_pg_dec`: 65 offsets, from `mmUVD_PGFSM_CONFIG` to `mmUVD_GPUIOV_STATUS`.
- `uvd0_uvddec`: 130 offsets, from `mmUVD_STATUS` to `mmUVD_SUVD_INT_ACK2`.
- `uvd0_ecpudec`: 28 offsets, from `mmUVD_VCPU_CACHE_OFFSET0` to `mmUVD_VCPU_IND_DATA`.
- `uvd0_uvd_mpcdec`: 20 offsets, from `mmUVD_MP_SWAP_CNTL` to `mmUVD_MPC_IND_DATA`.
- `uvd0_uvd_rbcdec`: 25 offsets, from `mmUVD_RBC_IB_SIZE` to `mmUVD_RBC_SWAP_CNTL`.
- `uvd0_lmi_adpdec`: 143 offsets, from `mmUVD_LMI_RE_64BIT_BAR_LOW` to `mmUVD_LMI_MIF_REF_LUMA_64BIT_BAR_HIGH`.
- `uvdctxind`: 31 indirect indices, from `ixUVD_CGC_MEM_CTRL` to `ixUVD_IH_SEM_CTRL`.

## Dependencies

The file has no `#include` directives and defines no C types, functions, enums, structs, or inline helpers. Its direct dependency is only the C preprocessor.

Practical consumers depend on external AMDGPU register-access code that understands the `mm...` plus `_BASE_IDX` convention and the separate `ix...` indirect-index convention. Correct writes also require bitfield knowledge from outside this offset-only header; this file provides register addresses, not field masks, shifts, legal values, sequencing rules, or timing requirements.

## Integration Points

This header integrates with VCN 3.0.0 hardware programming in the AMD DRM driver. Its constants are intended for code that brings up, configures, monitors, or resets the video hardware block.

Important integration surfaces include:

- Firmware and scheduler setup through `mmMMSCH_UCODE_ADDR`, `mmMMSCH_UCODE_DATA`, SRAM registers, VF context registers, mailbox registers, GPU IOV command/status registers, and MMSCH/LMI non-cache BAR registers.
- JPEG decode/encode command submission through ring-buffer, indirect-buffer, write/read pointer, VMID, interrupt, and reset registers in the JPEG and JRBC/JRBC_ENC groups.
- Decode-engine control through `mmUVD_STATUS`, semaphore registers, interrupt enable/status/ack registers, timeout registers, context IDs, reset controls, and SUVD status/control registers.
- Power and clock management through `mmUVD_PGFSM_*`, `mmUVD_CGC_*`, `mmUVD_SUVD_CGC_*`, memory power-state registers, and common JPEG clock-gating/performance registers.
- Memory-interface setup through the many `mmUVD_LMI_*_64BIT_BAR_LOW/HIGH` pairs, VMID registers, swap controls, urgent/latency/performance counters, cache/non-cache controls, and adapter indirect access registers.
- Debug and diagnostics through scratch registers, status registers, performance counters, interrupt status/ack registers, direct-SRAM access registers, indirect data/address pairs, and memory-check indirect indices.

## Risks

- These macros encode a hardware contract. A wrong offset or `_BASE_IDX` value can compile cleanly while causing reads or writes to the wrong register.
- The file is offset-only. It does not communicate bitfield layout, legal values, access size, read/write side effects, ordering requirements, or reset timing.
- `_BASE_IDX` values are not uniform across the file. MMSCH/JPEG/JMI/PG-style low blocks use base index `0`, while later VCN/LMI-style blocks use base index `1`; assuming a single base index would misaddress part of the register map.
- The `uvdctxind` entries are `ix*` indirect indices, not `mm*` MMIO offsets. Treating them like direct MMIO registers would use the wrong access path.
- The repeated low/high 64-bit BAR pairs are easy to damage with manual edits. Swapping a low/high register, using the wrong surface family, or dropping a matching pair would affect memory addressing.
- The register families touch firmware loading, ring submission, power gating, clock gating, interrupts, virtualization, and memory-interface state. Misuse can lead to GPU hangs, failed video decode/encode, incorrect virtualization behavior, or misleading diagnostics.

## Test/Build Signals

- Static structure signal: the header has 1,542 lines and ends with the include guard `#endif`.
- Macro pairing signal: this snapshot has 713 `mm*` offset macros and 713 matching `_BASE_IDX` macros.
- Base-index distribution signal: 302 `_BASE_IDX` macros have value `0`, and 411 have value `1`.
- Indirect-index signal: the `uvdctxind` block contributes 31 `ixUVD_*` macros without `_BASE_IDX` companions.
- Compile signal: translation units that include this file should not need additional declarations from the file itself, because it contains only preprocessor constants and comments.
- Behavioral validation is indirect and hardware dependent. Useful runtime signals would include successful VCN firmware/scheduler initialization, JPEG decode and encode ring submission, interrupt handling, power/clock-gating transitions, memory-interface programming, and diagnostic/status reads on hardware using the VCN 3.0.0 register layout.
