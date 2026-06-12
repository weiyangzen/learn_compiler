# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_1_0_sh_mask.h

## Purpose

This header defines OSS 1.0 register bitfield masks and shifts. It is the companion to `oss_1_0_d.h`: address macros from the `_d.h` file identify registers, while this file describes how to pack or unpack fields within those registers.

The file is entirely preprocessor metadata. It gives AMDGPU code named access to fields for chip strap IDs, render-backend disable masks, CP/UVD/VCE configuration, HDP and HDP_XDP behavior, IH ring/status/performance controls, DMA ring/IB/power controls, SEM mailbox configuration, SRBM status/reset/debug/perf fields, and XDMA overflow control.

## Important APIs/Data Structures

- Every field uses a `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` naming convention.
- Common single-register field groups include `IH_RB_CNTL`, `IH_CNTL`, `IH_STATUS`, `HDP_HOST_PATH_CNTL`, `HDP_MISC_CNTL`, `HDP_MEMIO_CNTL`, `HDP_XDP_D2H_FLUSH`, `DMA_CNTL`, `DMA_GFX_RB_CNTL`, `SRBM_STATUS`, `SRBM_STATUS2`, `SRBM_SOFT_RESET`, and `SRBM_DEBUG_SNAPSHOT`.
- Many security/client indexed registers expose only full-register `RESERVED` masks, indicating the header records the register footprint but not documented public subfields.
- HDP/XDP fields cover peer-to-peer BARs, mailbox addresses, direct-to-HDP flush commands, BAR update fields, high-address nibble fields, sticky status, debug address/data/mask fields, and host/side/SRBM configuration.
- SRBM fields cover power/request controls, status and busy indicators, CAM remap fields, soft reset bits for multiple GPU blocks, read-error requester bits, interrupt ack/status/mask, clock-enable delays, debug snapshots, and performance counters.
- There are no C data structures, functions, or inline routines.

## Control Flow

There is no executable control flow. The only control structure is the `OSS_1_0_SH_MASK_H` include guard. At compile time, driver code expands mask and shift macros inside register programming expressions.

Typical bitfield flow is:

1. Read a register using an address macro from `oss_1_0_d.h`, or prepare a write value.
2. Isolate a field with `<FIELD>_MASK`.
3. Shift field values with `<FIELD>__SHIFT`.
4. Write the updated value through the surrounding AMDGPU register access layer.

## Dependencies

- This header has no `#include` dependencies.
- It depends on the register names and offsets in `oss_1_0_d.h` for practical use.
- It depends on AMDGPU bitfield idioms that combine `*_MASK` and `*__SHIFT` with local helper macros or manual bit operations.
- Values are hardware-generation-specific to OSS 1.0.

## Integration Points

- Interrupt setup and service paths use IH fields such as `IH_RB_CNTL__RB_ENABLE`, `IH_RB_CNTL__RB_SIZE`, `IH_CNTL__ENABLE_INTR`, `IH_STATUS__RB_OVERFLOW`, and write-pointer address fields.
- HDP cache, host path, nonsurface, MEMIO, and XDP/P2P paths use fields such as cache invalidate bits, write-combine controls, tiling configuration, MEMIO send/op/strobe/error bits, D2H flush controls, and P2P BAR validity/address/flush fields.
- DMA ring setup uses `DMA_GFX_RB_CNTL` and `DMA_GFX_IB_CNTL` fields for ring enablement, ring size, swapping, read-pointer writeback, indirect-buffer enablement, and VMID forcing.
- SRBM reset and readiness paths use `SRBM_SOFT_RESET`, `SRBM_STATUS`, `SRBM_STATUS2`, `SRBM_DEBUG`, and `SRBM_DEBUG_SNAPSHOT` field definitions to coordinate reset sequencing and status polling.
- SEM mailbox users rely on `SEM_MAILBOX`, `SEM_MAILBOX_CONTROL`, `SEM_MAILBOX_CLIENTCONFIG`, and `SEM_MCIF_CONFIG` fields for side/host port routing and MC request swap behavior.

## Risks

- Masks and shifts must align exactly with the hardware register layout. Incorrect field metadata can silently corrupt neighboring fields.
- Some names contain legacy or unusual spelling, such as `SRBM_INT_CNTL__RDERR_INT_MASK_MASK` and `HDP_XDP_HDP_MC_CFG__HDP_MC_CFG_MC_STALL_ON_BUF_FULL_MASK_MASK`. Consumers may need to preserve these exact generated names.
- Several registers expose all bits as `RESERVED`; code should not treat that as permission to write arbitrary values.
- Field widths are not type-safe. Callers must ensure values are already bounded before shifting them into place.
- The `L` suffix appears on many masks in this OSS 1.0 header; portability expectations depend on normal kernel integer handling and should not be changed casually.

## Test/Build Signals

- Build signal: consumers compile when macro names match expected register-field names.
- Preprocessor signal: include guard `OSS_1_0_SH_MASK_H` prevents duplicate definitions on repeated include.
- Static review signal: every used address macro in `oss_1_0_d.h` should have compatible field masks here when the register is programmed by subfield.
- Runtime signal: successful interrupt ring initialization, HDP cache flushes, MEMIO transactions, DMA ring/IB setup, SRBM reset/status polling, and SEM mailbox operation validate these masks in practice.
- There are no standalone tests in this file; correctness is checked through driver compilation and hardware behavior.
