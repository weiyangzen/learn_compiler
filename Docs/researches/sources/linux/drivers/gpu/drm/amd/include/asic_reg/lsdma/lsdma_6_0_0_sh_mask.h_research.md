# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_6_0_0_sh_mask.h

## Purpose

This header defines the bit-field layout for LSDMA 6.0.0 registers. It complements `lsdma_6_0_0_offset.h`: the offset header tells consumers where a register is, while this file tells them how to build, mask, and decode individual fields in those registers.

The content is generated-style C preprocessor data. For each register field, the file provides `LSDMA_<REGISTER>__<FIELD>__SHIFT` and `LSDMA_<REGISTER>__<FIELD>_MASK` macros. Consumers use these constants to avoid hard-coded bit positions in AMDGPU LSDMA register programming.

## Important APIs and Data Structures

There are no runtime APIs, structs, or functions. The macro set is the API:

- Microcode fields: `LSDMA_UCODE_ADDR__VALUE`, `LSDMA_UCODE_DATA__VALUE`, and `LSDMA_UCODE_CHECKSUM__DATA`.
- Error injection and RAS-style fields: `LSDMA_ERROR_INJECT_CNTL__*`, `LSDMA_ERROR_INJECT_SELECT__*`, `LSDMA_EDC_COUNTER__*`, `LSDMA_EDC_COUNTER2__*`, `LSDMA_ECC_CNTL__ECC_DISABLE`, and `LSDMA_ERROR_LOG__*`.
- Status fields: `LSDMA_STATUS_REG__*`, `LSDMA_STATUS1_REG__*`, `LSDMA_STATUS2_REG__*`, `LSDMA_STATUS3_REG__*`, `LSDMA_STATUS4_REG__*`, plus PIO/PF/VF status fields for FIFO, idle, and error states.
- Power and clock fields: `LSDMA_POWER_GATING__*`, `LSDMA_PGFSM_CONFIG__*`, `LSDMA_MEM_POWER_CTRL__*`, and `LSDMA_CLK_CTRL__*`.
- Translation and memory-management fields: `LSDMA_UTCL1_CNTL__*`, `LSDMA_UTCL1_RD_STATUS__*`, `LSDMA_UTCL1_WR_STATUS__*`, invalidation registers, XNACK capture registers, timeout/page fields, and physical-address fields.
- Queue fields: `LSDMA_QUEUE0_*` and `LSDMA_QUEUE1_*` define RB enable/size/swap/writeback, write-pointer polling, IB enable/swap/VMID, context status, doorbell state, CSA address, AQL controls, preemption, watermark, and mid-command state fields.
- Performance fields: `LSDMA_PERFCNT_PERFCOUNTER*_CFG__*`, result-control fields, and counter result registers.

The masks use unsigned-looking long integer suffixes such as `0xFFFFFFFFL`. Consumers commonly combine these with helpers such as field-prep or direct shifts/masks.

## Control Flow

The file has no executable control flow. It is guarded by `_lsdma_6_0_0_SH_MASK_HEADER` and otherwise consists of macro definitions ordered by register.

Operational flow is implicit in field families. For example, queue enablement would use `RB_CNTL`, base pointer, read/write pointer, writeback, IB, doorbell, and status fields; error diagnostics would read status/error-log/EDC fields; power transitions would use `POWER_GATING` and `PGFSM` fields. The actual sequencing is implemented by LSDMA driver code outside this header.

## Dependencies

This header has no `#include` dependencies. It depends on the matching LSDMA 6.0.0 register names and offsets being selected by consumers, especially from `lsdma_6_0_0_offset.h`.

The file assumes the generated AMD register naming convention:

- `REGISTER__FIELD__SHIFT` gives the least significant bit position.
- `REGISTER__FIELD_MASK` gives the already-positioned field mask.
- Register section comments such as `//LSDMA_QUEUE0_RB_CNTL` group the fields for human readers and generated diff tools.

## Integration Points

The primary integration point is any LSDMA 6.0.0 code that reads or writes registers by symbolic fields. Typical consumers use these definitions to:

- Program queue ring buffers using `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_*`, and `RB_VMID` fields.
- Configure IB handling using `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `IB_BASE_*`, and size/offset fields.
- Enable and interpret doorbell behavior using `DOORBELL__ENABLE`, `DOORBELL__CAPTURED`, doorbell offset, and doorbell-log fields.
- Decode status and idle conditions before suspend, reset, preemption, or recovery.
- Program PIO copy/fill operations and inspect PIO errors such as VM holes, zero count, ECC, and NACK conditions.
- Configure UTCL1 invalidation, XNACK, page, timeout, and physical-address diagnostics for GPU virtual memory interactions.
- Configure performance counters and read counter results.

Because the header is specifically 6.0.0, it should be included only with the 6.0.0 offset map. Some register offsets and register availability differ in the 7.0.0 offset header, so using this field layout with another version needs explicit verification.

## Risks

A mask/shift mismatch can corrupt hardware state. The macros do not encode access type, reset value, reserved-bit policy, or read/modify/write requirements. Callers must preserve unrelated bits where the hardware requires it.

Several field names expose low-level error injection, ECC, power gating, clock control, and preemption controls. Incorrect writes could interrupt DMA execution, hide error signals, wedge queue processing, or interfere with power-management state machines.

Many queue fields are duplicated for queue 0 and queue 1. Copy/paste mistakes between `QUEUE0` and `QUEUE1` are plausible because field names are otherwise parallel. The file also includes reserved and dummy fields; their presence as macros does not mean they are safe for arbitrary programming.

The macro values use the C preprocessor without type safety. Mixing shifted values, raw field values, byte addresses, register offsets, or masks from another ASIC revision will compile but can produce invalid MMIO writes.

## Test and Build Signals

This file is validated mainly by build and hardware integration:

- C compilation of AMDGPU code that includes the header and uses its macros without redefinition or missing-symbol errors.
- Static checks or generated-header comparison against the source register database, if available.
- Unit-style compile tests for helper expressions that combine masks and shifts, especially for multi-bit fields.
- Runtime tests on LSDMA 6.0.0 hardware covering queue bring-up, doorbell updates, IB execution, PIO copy/fill, preemption, suspend/resume, and error/status decode paths.
- Negative-path diagnostics, where available, for ECC/error injection, XNACK, VM hole, and timeout reporting.
