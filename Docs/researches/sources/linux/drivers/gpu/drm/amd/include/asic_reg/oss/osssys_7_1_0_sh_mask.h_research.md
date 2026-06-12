# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_1_0_sh_mask.h

## Purpose

This generated AMDGPU ASIC register header defines shift and mask macros for the OSSSYS 7.1.0 interrupt-handler and semaphore register fields in address block `osssys_osssysdec`. It contains no functions or runtime state; its role is to make register bit composition and decoding version-specific, named, and reviewable.

## Important APIs/data structures

The exported API is the AMD generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macro pattern.

Key field groups:

- `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and matching `_MM` variants map VMIDs to 16-bit PASIDs.
- `IH_COOKIE_0` through `IH_COOKIE_7` describe interrupt-vector cookie fields: client/source/ring/VM IDs, timestamp, PASID source, force-to-PF flag, and 128 bits of context ID.
- `IH_RB_*` and `IH_RB_*_RING1` describe ring-buffer enablement, size, read/write pointers, base addresses, writeback address fields, overflow flags, doorbell read-pointer programming, and memory-controller attributes.
- `IH_CNTL`, `IH_CNTL2`, `IH_CLK_CTRL`, `IH_MEM_POWER_CTRL`, and `IH_MEM_POWER_CTRL2` expose global timing, clock-gating override, self interrupt write-pointer update, and memory power-gating controls.
- `IH_STATUS`, `IH_RB_STATUS`, `IH_VF_RB_STATUS*`, and `IH_VF_RB1_STATUS*` expose idle, full, overflow, full-drain, BIF interrupt line, and per-VF ring status.
- `IH_STORM_CLIENT_LIST_CNTL`, `IH_LIMIT_INT_RATE_CNTL`, `IH_INT_FLOOD_*`, `IH_MSI_STORM_*`, and `IH_INT_DROP_*` define interrupt storm limiting, flood detection, client matching, and selective interrupt dropping.
- `IH_CLIENT_CFG*`, `IH_RING1_CLIENT_CFG_*`, `IH_CID_REMAP_*`, `IH_CLIENT_CREDIT_ERROR`, and `IH_CREDIT_STATUS` define client classification, ring selection, credit return, and client-ID remapping fields.
- `IH_GPU_IOV_VIOLATION_LOG*`, `IH_COOKIE_REC_VIOLATION_LOG`, `IH_MMHUB_ERROR`, and `IH_MMHUB_CNTL` expose virtualization, cookie-record, and MMHUB error/control fields.
- `SEM_MAILBOX` and `SEM_MAILBOX_CLEAR` define the 16-bit semaphore mailbox and clear fields.

## Control flow

The file has no executable control flow. The implied driver flow is performed by consumers that pair these field definitions with OSSSYS 7.1.0 register offsets:

1. Program PASID lookup-table entries and client configuration fields for VM, VF, and interrupt-source routing.
2. Configure interrupt ring buffers by composing `IH_RB_CNTL` or `IH_RB_CNTL_RING1`, base-address, writeback-address, and doorbell fields.
3. Enable interrupt handling and optional ring1 routing while monitoring read/write pointers and overflow flags.
4. Decode interrupt cookies and last-interrupt information using the cookie, PASID, timestamp, context-ID, and VF fields.
5. Use status, flood, storm, credit, violation, and MMHUB fields to diagnose back pressure, dropped interrupts, invalid access, or memory-fabric errors.

Multi-bit fields require masking and shifting for extraction. Single-bit flags such as `RB_ENABLE`, `RB_OVERFLOW`, `INT_DROPPED`, clock overrides, and memory power states should be treated as boolean register bits.

## Dependencies

The file depends only on the C preprocessor and its include guard `_osssys_7_1_0_SH_MASK_HEADER`. It is designed to be consumed with the matching OSSSYS 7.1.0 offset definitions and AMDGPU register-access helpers that perform read-modify-write operations.

## Integration points

This header integrates with AMDGPU interrupt-handler setup, interrupt decoding, SR-IOV/VF routing, doorbell programming, interrupt storm mitigation, and diagnostics for OSSSYS 7.1.0 hardware. The companion offset header supplies register addresses; this file supplies the bit layout for each register.

The ring-buffer fields connect to interrupt queue allocation and writeback memory programming. Cookie and last-interrupt fields connect to interrupt decode paths. Client configuration, credit, and remap fields connect the OSS interrupt handler to hardware clients that produce interrupts. Flood, storm, and drop controls are integration points for robustness under high interrupt rates.

## Risks

These masks are ASIC-version-specific. Using them with another OSSSYS revision can silently write the wrong bits even when register names look similar. Several fields are security- or isolation-sensitive, including PASID LUTs, PF/VF selection, force-to-PF, client remapping, interrupt drop matching, and IOV violation logging.

Ring-buffer pointer and address fields have alignment encoded in their shifts and masks, such as read/write pointer offsets starting at bit 2 and doorbell offsets limited to 26 bits. Unmasked values can corrupt neighboring control bits, especially in command/control registers that mix counters, enables, and clear-on-write flags. Status registers also combine per-VF bitmaps with global status bits, so diagnostics must decode each field with the matching mask.

## Test/build signals

Compile coverage comes from AMDGPU code that includes this generated header for OSSSYS 7.1.0 builds. Static validation should compare every shift and mask against the AMD register database and the matching offset header.

Runtime signals include successful interrupt ring initialization, correct write-pointer writeback, no unexpected ring overflow during interrupt load, valid PASID/VMID/client decoding in interrupt cookies, expected behavior for interrupt storm/drop controls, and correct reporting of VF, IOV, MMHUB, and credit-error status on hardware or targeted diagnostics.
