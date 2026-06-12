# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_sh_mask.h

## Purpose

This header provides generated shift and mask constants for the AMD LSDMA 7.0.0 register block `lsdma0_lsdma0dec`. It is not executable driver logic; it is a hardware register contract used by low-level AMDGPU code to compose register values, decode status bits, configure copy-engine rings, program PIO transfers, and interpret fault, interrupt, power, queue, and performance-counter state.

## Important APIs/data structures

The exported API is a flat macro namespace. Each register field is represented by a `REGISTER__FIELD__SHIFT` macro and a matching `REGISTER__FIELD_MASK` macro. Full-width fields use `0xFFFFFFFFL`; aligned address fields expose low-bit-shifted masks such as `0xFFFFFFFCL` or `0xFFFFFFE0L`.

Important register groups include:

- Microcode access and public register typing: `LSDMA_UCODE_ADDR`, `LSDMA_UCODE_DATA`, `LSDMA_PUB_REG_TYPE0`, and `LSDMA_PUB_REG_TYPE3`.
- Error injection and diagnostics: `LSDMA_ERROR_INJECT_CNTL`, `LSDMA_ERROR_INJECT_SELECT`, `LSDMA_EDC_COUNTER`, `LSDMA_EDC_COUNTER2`, `LSDMA_ECC_CNTL`, and `LSDMA_ERROR_LOG`.
- Engine status: `LSDMA_STATUS_REG`, `LSDMA_STATUS1_REG`, `LSDMA_STATUS2_REG`, `LSDMA_STATUS3_REG`, and `LSDMA_STATUS4_REG`.
- MMU and address translation: `LSDMA_UTCL1_CNTL`, `LSDMA_UTCL1_WATERMK`, `LSDMA_UTCL1_RD_STATUS`, `LSDMA_UTCL1_WR_STATUS`, invalidation registers, XNACK registers, timeout/page controls, `LSDMA_PHYSICAL_ADDR_LO`, and `LSDMA_PHYSICAL_ADDR_HI`.
- PIO transfer controls: `LSDMA_PIO_SRC_ADDR_*`, `LSDMA_PIO_DST_ADDR_*`, `LSDMA_PIO_COMMAND`, `LSDMA_PIO_CONSTFILL_DATA`, `LSDMA_PIO_CONTROL`, `LSDMA_PIO_STATUS`, and `LSDMA_PF_PIO_STATUS`.
- Queue controls for queue 0 and queue 1: ring-buffer control/base/read-pointer/write-pointer/polling/writeback, indirect-buffer control/base/size/offset, context-save area, AQL, preempt, context status, doorbell, watermark, dummy, and mid-command registers.
- Power and clock control: `LSDMA_POWER_GATING`, `LSDMA_PGFSM_CONFIG`, `LSDMA_PGFSM_WRITE`, `LSDMA_PGFSM_READ`, `LSDMA_MEM_POWER_CTRL`, `LSDMA_CLK_CTRL`, and `LSDMA_CNTL`.
- Performance counters: `LSDMA_PERFCNT_PERFCOUNTER*_CFG`, `LSDMA_PERFCNT_PERFCOUNTER_RSLT_CNTL`, `LSDMA_PERFCNT_MISC_CNTL`, `LSDMA_PERFCNT_PERFCOUNTER_LO`, and `LSDMA_PERFCNT_PERFCOUNTER_HI`.

## Control flow

There is no C control flow. The effective control flow is in consumers that perform read-modify-write operations using these constants:

1. Select a register address from the paired offset header for LSDMA 7.0.0.
2. Build a value by shifting field values by `__SHIFT` and applying `MASK`.
3. Write the register through the AMDGPU register I/O layer.
4. Read status registers and decode fields with the same masks and shifts.

Queue-related macros model the hardware sequencing of ring setup: enable and size the ring, program base addresses, configure read/write pointers and writeback, configure IB/AQL/preemption behavior, enable doorbells, then poll status or interrupt fields. PIO macros model a simpler path: program source/destination addresses, control attributes such as VMID and system/GPA/cache hints, issue a command count or constant fill, and inspect PIO status/error bits.

## Dependencies

This file depends only on the C preprocessor and its include guard `_lsdma_7_0_0_SH_MASK_HEADER`. It has no includes of its own. It is intended to be included with matching LSDMA register offset headers and higher-level AMDGPU helper macros that know how to use `*_MASK` and `*_SHIFT` values.

The constants are tightly coupled to the hardware generation. They should be used only with matching LSDMA 7.0.0 register offsets and compatible ASIC/IP discovery data.

## Integration points

This header integrates with AMDGPU LSDMA bring-up, reset, ring management, PIO DMA programming, interrupt handling, VM/TLB invalidation, power management, and diagnostics. Consumers normally pair the field constants here with register offset macros from an `lsdma_7_0_0_offset.h` style file and with generated register access helpers.

The queue 0 and queue 1 blocks are intentionally parallel, so code can share setup logic parameterized by queue instance. The PIO fields overlap conceptually with the newer LSDMA 7.1.0 PIO-only headers in this work item, but this file contains a wider 7.0.0 engine contract including rings, microcode, UTCL1, and global status fields.

## Risks

The main risk is silent hardware misprogramming if a field mask or shift is paired with the wrong IP version or wrong register offset. Address fields have alignment encoded in masks, so callers that forget the implied low-bit shift can truncate or misplace addresses. Multi-bit status fields such as `SEM_RESP_STATE`, queue exception fields, XNACK status, and PIO `CMD_PROCESSING` must be decoded as fields rather than single booleans.

Several masks expose reserved or dummy fields. Writing non-reset values into reserved areas can be unsafe unless the corresponding hardware programming guide requires it. Error injection macros are especially sensitive because they can deliberately trigger poison/ECC paths. Queue preemption, doorbell, and writeback fields affect command submission liveness and can cause hangs if mixed with stale ring state.

## Test/build signals

A build signal is successful preprocessing/compilation of AMDGPU objects that include this generated header. There are no local unit tests for the header itself. Practical validation comes from ASIC-specific boot, ring tests, PIO copy or constant-fill tests, VM fault/invalidation tests, suspend/resume or power-gating tests, and interrupt/error-path diagnostics that exercise the status and fault masks.

Because this is generated register metadata, review should check consistency against the matching AMD register database and against any paired `*_offset.h` header. Diff noise is expected when the register generator changes, but field additions, removed masks, and changed alignment masks deserve hardware-version review.
