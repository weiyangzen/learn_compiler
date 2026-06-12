# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_sh_mask.h

## Purpose

This generated AMDGPU register header defines bit-field shifts and masks for SDMA0 hardware block version 4.0. It lets driver code construct, extract, and test fields in SDMA0 registers without embedding numeric bit positions or masks directly in C code.

The file covers the `sdma0_sdma0dec` address block and exports 783 `__SHIFT` macros plus 783 matching `_MASK` macros. It is the field-definition companion to the 4.0 offset and default headers.

## Important APIs/Data Structures

The public API is macro pairs named by register and field:

- Header guard: `_sdma0_4_0_SH_MASK_HEADER`.
- Shift macros such as `SDMA0_CNTL__UTC_L1_ENABLE__SHIFT`.
- Mask macros such as `SDMA0_CNTL__UTC_L1_ENABLE_MASK`.
- Register-comment sections beginning with names like `//SDMA0_UCODE_ADDR`, `//SDMA0_STATUS_REG`, `//SDMA0_UTCL1_CNTL`, `//SDMA0_GFX_RB_CNTL`, and `//SDMA0_RLC1_MIDCMD_CNTL`.

Important field groups include:

- VM and virtualization: `SDMA0_VM_CNTL__CMD`, `SDMA0_VM_CTX_*`, `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`, and `SDMA0_VF_ENABLE`.
- Public/context register classification: `SDMA0_CONTEXT_REG_TYPE*` and `SDMA0_PUB_REG_TYPE*`.
- Power/clock/control: `SDMA0_POWER_CNTL`, `SDMA0_CLK_CTRL`, `SDMA0_CNTL`, `SDMA0_FREEZE`, and phase quantum registers.
- Status and diagnostics: `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_ERROR_LOG`, EDC counters, and performance counters.
- UTCL1 translation/cache state: `SDMA0_UTCL1_CNTL`, watermarks, read/write status, invalidation, XNACK, timeout, and page fields.
- Queue families: `SDMA0_GFX_*`, `SDMA0_PAGE_*`, `SDMA0_RLC0_*`, and `SDMA0_RLC1_*` ring-buffer, indirect-buffer, doorbell, context, watermark, preempt, AQL, and mid-command fields.

## Control Flow

There is no runtime control flow. Driver code uses these macros as operands in bit operations:

1. Select the register offset from `sdma0_4_0_offset.h`.
2. Compose or decode a value using a field's `__SHIFT` and `_MASK` macros.
3. Write the value to hardware or interpret a value read from hardware.

The structure proceeds register by register in hardware order. For each register, shift definitions generally appear before mask definitions, making field pairs easy to audit.

## Dependencies

This header has no include dependencies. It depends on consumers using normal integer bit operations and the AMDGPU register helper conventions. Semantically it depends on the same SDMA0 4.0 register specification as `sdma0_4_0_offset.h` and `sdma0_4_0_default.h`.

The field names are tightly coupled to the offset header's register names. For example, `SDMA0_GFX_RB_CNTL__RB_ENABLE_MASK` only makes sense when applied to the register named `mmSDMA0_GFX_RB_CNTL`.

## Integration Points

The macros integrate with all SDMA0 programming paths that need field-level control. Queue setup uses fields for ring enable, size, VMID, pointer writeback, polling, IB enable, doorbell enable/capture, AQL controls, and context status. Power and clock management uses `POWER_CNTL` and `CLK_CTRL` fields. VM and memory-management paths use UTCL1, VM context, XNACK, invalidation, and page-fault status fields. Debug and recovery paths use status, error, EDC, performance, freeze, preempt, and mid-command fields.

The repeated GFX/PAGE/RLC0/RLC1 field patterns allow shared code to manipulate similar SDMA contexts, but each macro is still fully expanded and explicit. The PAGE block is part of this 4.0 field surface and should not be assumed for headers that omit PAGE registers.

## Risks

Incorrect masks or shifts are high impact because field writes may preserve or modify unintended bits. Risks are especially significant for fields controlling VMIDs, privilege, ring enable, writeback addresses, doorbells, preemption, power gating, and error interrupts.

Manual edits are risky because the file is generated and contains many paired constants. A missing pair, typo, wrong suffix, or cross-version use may still compile if the consumer references only existing names but can corrupt hardware programming. Another risk is failing to apply masks consistently when composing values; these macros define the contract but do not enforce safe read-modify-write behavior.

## Test/Build Signals

Build signals include successful preprocessing and compilation of SDMA 4.0 AMDGPU paths. Static checks can verify that each field has both a `__SHIFT` and `_MASK` macro and that field sections correspond to register names in the 4.0 offset header. Runtime signals include SDMA ring bring-up, IB submission, VM fault handling, page/XNACK behavior, preemption, doorbell updates, power-management transitions, error injection or EDC checks, and debug register dumps matching expected bit interpretation.
