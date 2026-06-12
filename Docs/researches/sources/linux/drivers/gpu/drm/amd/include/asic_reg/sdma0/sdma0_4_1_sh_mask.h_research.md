# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_1_sh_mask.h

## Purpose

This header is a generated-style register field definition file for the AMD DRM SDMA0 4.1 register block. It contains C preprocessor constants that describe bit positions and bit masks for fields inside SDMA0 memory-mapped registers. The file has no executable logic; its purpose is to let SDMA initialization, queue management, interrupt handling, power management, virtualization, and diagnostic code build or decode 32-bit register values without hard-coding raw bit numbers at each use site.

The file is scoped to the `sdma0_sdma0dec` address block and specifically describes SDMA instance 0. Its paired address/offset header is expected to provide register addresses, while this file provides the `__SHIFT` and `_MASK` values used to pack and unpack fields at those addresses.

## Important APIs/Data Structures

The only public interface is the macro namespace. Each field is represented by one or both of:

- `SDMA0_<REGISTER>__<FIELD>__SHIFT`: the least-significant bit position of the field.
- `SDMA0_<REGISTER>__<FIELD>_MASK`: the already-shifted mask for the field within the 32-bit register value.

Important register groups include:

- Microcode and VM programming: `SDMA0_UCODE_ADDR`, `SDMA0_UCODE_DATA`, `SDMA0_VM_CNTL`, `SDMA0_VM_CTX_LO`, `SDMA0_VM_CTX_HI`, and `SDMA0_VM_CTX_CNTL`.
- SR-IOV and virtualization state: `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`, and `SDMA0_GPU_IOV_VIOLATION_LOG`.
- Register classification masks: `SDMA0_CONTEXT_REG_TYPE0` through `SDMA0_CONTEXT_REG_TYPE3` and `SDMA0_PUB_REG_TYPE0` through `SDMA0_PUB_REG_TYPE3`. These encode which SDMA0 registers belong to context-save/restore or public register groups.
- Global SDMA controls and status: `SDMA0_POWER_CNTL`, `SDMA0_CLK_CTRL`, `SDMA0_CNTL`, `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_FREEZE`, `SDMA0_ERROR_LOG`, and related performance/EDC registers.
- Translation/cache and memory-interface controls: `SDMA0_MMHUB_CNTL`, `SDMA0_UTCL1_CNTL`, `SDMA0_UTCL1_*`, `SDMA0_HBM_PAGE_CONFIG`, `SDMA0_GB_ADDR_CONFIG`, and `SDMA0_GB_ADDR_CONFIG_READ`.
- Queue/context register families for `GFX`, `RLC0`, and `RLC1`: ring-buffer control/base/read-pointer/write-pointer fields, indirect-buffer control/base/size fields, doorbell state, context status, context-save-area addresses, preemption, AQL controls, minor pointer updates, and mid-command state.

The file uses include guards only; it declares no structs, enums, functions, inline helpers, or storage.

## Control Flow

There is no runtime control flow in this source file. The preprocessor expands constants into consumers that perform register reads, writes, read-modify-write updates, context save/restore, or debug decoding.

The effective control pattern at integration sites is:

1. Read or construct a 32-bit SDMA register value.
2. Clear a field using the corresponding `_MASK`.
3. Insert a shifted field value using the matching `__SHIFT`.
4. Write the resulting value to the SDMA0 register, or decode a read value by applying `_MASK` and shifting back by `__SHIFT`.

The register families mirror hardware control flow rather than software flow: program microcode and VM context, configure global SDMA behavior, configure queue ring buffers and IB state, enable doorbells/polling, then monitor status, preemption, error, and context-save fields.

## Dependencies

This header has no `#include` dependencies. It depends on the C preprocessor and on consumers including it alongside compatible SDMA0 4.1 register address definitions.

Semantic dependencies are hardware-facing:

- The mask/shift values must match the SDMA0 4.1 hardware specification.
- Consumers must use the SDMA0-specific macro names with SDMA0 register addresses, not with SDMA1 or another IP revision.
- Address low fields such as `*_ADDR_LO`, `*_RB_RPTR_ADDR_LO`, `*_CSA_ADDR_LO`, and `*_DOORBELL_OFFSET` often start at bit 2 or bit 5, reflecting hardware alignment requirements that callers must preserve.
- Several full-width data/status fields use `0xFFFFFFFFL`; consumers should treat these as 32-bit register fields even when the host compiler's `long` is wider.

## Integration Points

The file integrates with AMDGPU SDMA code through register access helpers and generated register address headers. Typical consumers use these macros when:

- Loading SDMA microcode through `SDMA0_UCODE_ADDR` and `SDMA0_UCODE_DATA`.
- Enabling or disabling SDMA features in `SDMA0_CNTL`, including trap, UTC L1, semaphore wait interrupt, data/fence byte swapping, mid-command preemption, world switch, auto context switch, context-empty interrupt, frozen interrupt, and IB preempt interrupt bits.
- Managing power and clocks using `SDMA0_POWER_CNTL`, `SDMA0_POWER_CNTL_IDLE`, `SDMA_POWER_GATING`, `SDMA_PGFSM_*`, and `SDMA0_CLK_CTRL`.
- Configuring GFX/RLC queues with `*_RB_CNTL`, `*_RB_BASE`, `*_RB_RPTR`, `*_RB_WPTR`, write-pointer polling, indirect-buffer control/base/size, doorbell enable/capture, and AQL packet controls.
- Handling queue switching and preemption via `*_CONTEXT_STATUS`, `*_CONTEXT_CNTL`, `*_PREEMPT`, `*_MIDCMD_DATA*`, and `*_MIDCMD_CNTL`.
- Collecting diagnostics from `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_ERROR_LOG`, EDC counters, performance counters, and IOV violation logs.
- Building register allowlists or save/restore masks through the `CONTEXT_REG_TYPE*` and `PUB_REG_TYPE*` bitmaps.

Because this header is purely macro data, its integration contract is compile-time compatibility: macro names, masks, and shifts must align with the register names used by surrounding driver code.

## Risks

- Incorrect mask or shift values can cause silent hardware misprogramming, especially in control fields such as ring-buffer enable, VMID, preemption, doorbell, power gating, and context-switch control.
- SDMA0/SMDMA revision confusion is easy: the `sdma0_4_1` namespace should not be mixed with a different SDMA generation or instance unless that consumer intentionally supports identical layouts.
- Reserved fields are defined in many registers. Driver code should avoid setting reserved bits unless a hardware workaround explicitly requires it.
- Address and offset fields encode alignment by omitting low bits. Callers that shift incorrectly can truncate addresses, produce unaligned register values, or point writeback/CSA/IB/ring-buffer state at the wrong memory.
- `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on the usual kernel assumptions for 32-bit register manipulation. Code should avoid signed arithmetic interpretations and should keep values in unsigned 32-bit types where possible.
- The repeated `GFX`, `RLC0`, and `RLC1` queue families are structurally similar, which makes copy/paste bugs likely when selecting the wrong queue macro prefix.

## Test/Build Signals

- The file is 1,658 lines and contains 1,416 `#define` entries for shift/mask-style constants.
- A preprocessing or kernel build including this header is the primary compile-time signal: there are no functions to unit test in isolation.
- Useful local sanity checks are structural: confirm the include guard exists, verify every intended field has matching `__SHIFT` and `_MASK` macros where applicable, and compare masks against shifted field widths in generated register specifications.
- Runtime validation must come from SDMA driver tests or hardware bring-up paths: successful SDMA microcode load, queue initialization, ring-buffer pointer updates, doorbell operation, IB execution, preemption/context-switch behavior, power-management transitions, and clean status/error logs.
- No checklist was edited for this work item.
