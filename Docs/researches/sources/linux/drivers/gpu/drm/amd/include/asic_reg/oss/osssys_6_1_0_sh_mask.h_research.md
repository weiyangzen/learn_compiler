# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_6_1_0_sh_mask.h

## Purpose

This header defines bit shifts and masks for the AMD OSSSYS 6.1.0 register block. It is the bitfield companion to the OSSSYS 6.1.0 offset header: offsets identify which register to access, while this file identifies how to encode and decode fields within those 32-bit registers.

The covered surface is the OSS interrupt handler and SEM mailbox block, including VMID/PASID LUTs, interrupt cookies, ring-buffer control, doorbells, retry CAMs, version/status/performance registers, DSM matching, VF ring status, flood/storm controls, credit/error logs, GPU IOV violation logs, memory/clock controls, active function and virtual reset state, client configuration, client ID remapping, MMHUB controls, and interrupt-drop matching.

## Important APIs/Data Structures

The public API is the generated macro convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field's bit mask.

Important register families include:

- `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and `_MM` equivalents, each with a 16-bit `PASID` field.
- `IH_COOKIE_0` through `IH_COOKIE_7`, which define interrupt-cookie client/source/ring/VM metadata, timestamp fragments, PASID fields, PASID source, and context ID fragments.
- `IH_RB_CNTL`, `IH_RB_RPTR`, `IH_RB_WPTR`, `IH_RB_BASE`, `IH_RB_BASE_HI`, `IH_RB_WPTR_ADDR_*`, and doorbell fields for the primary IH ring.
- `IH_RB_CNTL_RING1`, `IH_RB_RPTR_RING1`, `IH_RB_WPTR_RING1`, `IH_RB_BASE_RING1`, `IH_RB_BASE_HI_RING1`, and `IH_DOORBELL_RPTR_RING1` for the secondary ring.
- `IH_CLK_CTRL`, `IH_MEM_POWER_CTRL`, and `IH_MEM_POWER_CTRL2` for clock soft overrides and memory power behavior of IH buffer, retry CAM, and PASID LUT memories.
- `IH_STATUS`, `IH_RB_STATUS`, `IH_VF_RB_STATUS*`, and `IH_VF_RB1_STATUS*` for global ring state, per-VF full/drain/overflow state, interrupt-line state, and memory power-gating state.
- `IH_DSM_MATCH_*`, `IH_LIMIT_INT_RATE_CNTL`, `IH_RETRY_INT_CAM_CNTL`, `IH_INT_FLOOD_*`, `IH_STORM_CLIENT_LIST_CNTL`, and `IH_MSI_STORM_*` for interrupt filtering, retry, rate limiting, flood detection, and storm mitigation.
- `IH_GPU_IOV_VIOLATION_LOG`, `IH_GPU_IOV_VIOLATION_LOG2`, `IH_COOKIE_REC_VIOLATION_LOG`, `IH_CLIENT_CREDIT_ERROR`, `IH_CREDIT_STATUS`, and `IH_MMHUB_ERROR` for diagnostics and error reporting.
- `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG*`, `IH_RING1_CLIENT_CFG_*`, `IH_CID_REMAP_*`, `IH_CHICKEN`, `IH_MMHUB_CNTL`, and `IH_INT_DROP_*` for virtualization, routing, remapping, protection, MMHUB tagging, and selective interrupt dropping.
- `SEM_MAILBOX`, `SEM_MAILBOX_CLEAR`, and reserved `*_REGISTER_LAST_PART*` markers.

The file defines no C structures; the hardware register layout is represented through macro families.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard `_osssys_6_1_0_SH_MASK_HEADER`.

Consumer control flow is built around register access:

1. Use a `reg...` offset from the paired OSSSYS 6.1.0 offset header.
2. Build register values by shifting field values with `__SHIFT` and constraining them with `_MASK`.
3. Write the resulting value through AMDGPU MMIO helpers.
4. Decode readback and status values by applying `_MASK` and shifting back by `__SHIFT`.

Many fields are status or clear bits, so higher-level code must respect hardware-specific read/modify/write and write-one-to-clear behavior documented outside this header.

## Dependencies

This header has no `#include` directives and no direct C dependencies. It depends on:

- The matching OSSSYS 6.1.0 register-offset header for register addresses.
- AMDGPU register access helpers and any local bitfield helper macros used by consumers.
- The generated hardware register database or ASIC documentation that defines the numeric masks and shifts.

The macro names are global. Correct include ordering and ASIC-version selection are important because many register names also exist in the OSSSYS 6.0.0 mask header with overlapping but not identical field coverage.

## Integration Points

This file integrates into OSSSYS 6.1.0 AMDGPU paths that manage interrupts and virtualization-facing interrupt routing:

- Ring initialization uses `IH_RB_CNTL*`, ring base, read/write pointer, writeback address, and doorbell fields to configure primary and ring1 IH buffers.
- Interrupt decode and logging use `IH_COOKIE_*`, `IH_LAST_INT_INFO*`, VMID LUT, PASID, timestamp, context, client, source, and ring fields.
- Flow-control and recovery code uses retry CAM, flood, storm, rate-limit, credit, and MMHUB error fields to detect dropped or throttled interrupts and client credit problems.
- Virtualization code uses active function ID, virtual reset request, VF ring status, client config, CID remap, GPU IOV violation logs, and interrupt-drop match fields.
- Power-management and low-power code uses clock override, memory power control, and status power-gated fields.
- SEM mailbox users apply the mailbox and clear masks to pass or clear host-port values.

Compared with the 6.0.0 mask header, this 6.1.0 revision includes additional explicit fields for GPU IOV violation logs, active function ID, virtual reset request, client config data2, MMHUB control, and expanded interrupt-drop matching.

## Risks

- Hardware bitfield constants are brittle. A wrong shift or mask can cause valid builds with incorrect MMIO programming.
- This file must stay paired with OSSSYS 6.1.0 offsets. Mixing offset and mask revisions can misconfigure rings, power controls, storm mitigation, or virtualization routing.
- Fields that look like ordinary booleans may have side effects, especially clear bits, reset requests, overflow clears, and interrupt-drop status bits.
- Dense per-client and per-VF bitmaps can be misread if caller code assumes client numbering starts at zero where the hardware names start at one, or vice versa.
- Address and pointer fields have alignment constraints encoded in masks and shifts. Ignoring those constraints can break writeback pointers or ring pointer accounting.
- Reserved fields and last-part markers are documented by masks but should not be treated as safe writable feature fields.

## Test/Build Signals

Useful validation signals include:

- Successful AMDGPU compilation for ASIC paths that include OSSSYS 6.1.0 headers, with no macro redefinition conflicts.
- Register smoke tests on matching hardware that read `IH_VERSION`, status, and ring registers at the paired offsets and see expected values.
- IH ring initialization tests confirming interrupts arrive, read/write pointers advance, writeback addresses update, and overflow/flood states are reported and cleared correctly.
- Storm/rate-limit/retry-CAM diagnostics that exercise `IH_LIMIT_INT_RATE_CNTL`, `IH_RETRY_INT_CAM_CNTL`, `IH_INT_FLOOD_*`, and `IH_MSI_STORM_*`.
- SR-IOV or virtualization tests covering active function ID, virtual reset request, VF ring status, client routing, CID remapping, IOV violation logs, and interrupt-drop match behavior.
- Static comparison of the generated masks/shifts against the authoritative ASIC register database.
