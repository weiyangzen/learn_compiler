# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma6/sdma6_4_2_2_offset.h

## Purpose

This header defines register offset macros for the AMD SDMA6 block variant `sdma6_4_2_2`. It is a generated-style register map for the `sdma6_sdma6dec` address block, whose comment records a base address of `0x7c000`. The file does not implement behavior; it supplies symbolic names that other AMDGPU code can use when programming SDMA microcode, VM context handling, ring buffers, indirect buffers, doorbells, preemption, status, error logging, performance counters, and per-queue state.

The header is protected by `_sdma6_4_2_2_OFFSET_HEADER` and contains only preprocessor definitions. It provides 507 offset macros and 507 matching `_BASE_IDX` macros. Every observed `_BASE_IDX` value is `1`, indicating that the offsets are intended to be interpreted relative to base-index slot 1 in the register access layer.

## Important APIs/Data Structures

There are no C functions, structs, enums, or runtime data structures. The public interface is the macro namespace:

- `mmSDMA6_<REGISTER>`: register offset values within the SDMA6 block, such as `mmSDMA6_UCODE_ADDR` at `0x0000`, `mmSDMA6_CNTL` at `0x001c`, and `mmSDMA6_STATUS_REG` at `0x0025`.
- `mmSDMA6_<REGISTER>_BASE_IDX`: base index selectors paired with each register macro. In this file they are consistently defined as `1`.
- Per-queue register families: `mmSDMA6_GFX_*`, `mmSDMA6_PAGE_*`, and `mmSDMA6_RLC0_*` through `mmSDMA6_RLC7_*`.

The common register region covers SDMA engine-level configuration and diagnostics. Notable groups include microcode access (`UCODE_ADDR`, `UCODE_DATA`, `UCODE_CHECKSUM`), VM and virtualization controls (`VM_CNTL`, `VM_CTX_LO`, `VM_CTX_HI`, `VF_ENABLE`, `VIRT_RESET_REQ`), power and clock controls (`POWER_CNTL`, `POWER_CNTL_IDLE`, `CLK_CTRL`, `ULV_CNTL`), status and error reporting (`STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `ERROR_LOG`, `GPU_IOV_VIOLATION_LOG`), UTCL1 translation/cache controls, atomic controls, EDC counters, and performance counters.

Each queue family exposes a repeated register layout for ring-buffer and indirect-buffer operation. The pattern includes `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, write-pointer polling controls and addresses, `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `IB_SUB_REMAIN`, `PREEMPT`, `DUMMY_REG`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, and `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

## Control Flow

This file has no executable control flow. Its effective compile-time flow is:

1. The include guard prevents duplicate macro definitions.
2. The common SDMA6 register offsets are declared first, starting at `mmSDMA6_UCODE_ADDR`.
3. Queue-specific register blocks follow in a regular sequence: GFX, PAGE, then RLC0 through RLC7.
4. Each register offset is immediately paired with a `_BASE_IDX` macro.

The queue blocks use a consistent stride-like layout. `GFX_RB_CNTL` starts at `0x0080`, `PAGE_RB_CNTL` at `0x00d8`, and `RLC0_RB_CNTL` through `RLC7_RB_CNTL` then advance from `0x0130` to `0x0398` in regular `0x58` increments. This regularity matters because driver code may use generated tables or repeated programming sequences that assume these families have matching layouts.

## Dependencies

The header has no `#include` dependencies and uses only the C preprocessor. Its real dependencies are external conventions:

- The AMDGPU register access macros or tables that consume `mm...` and `_BASE_IDX` pairs.
- Companion headers for bit fields, masks, or shifts for the same SDMA6 version. This file only gives offsets, not bit meanings.
- Hardware documentation or generated register databases that define the authoritative SDMA6 register layout.
- Kernel build configuration that selects the AMDGPU driver paths where this generated ASIC register header is included.

Because this file is pure macro data, dependency correctness is mostly about naming, offset values, and synchronization with related register headers rather than link-time symbols.

## Integration Points

The macros integrate with AMDGPU SDMA initialization, reset, queue management, firmware loading, and diagnostics. Likely usage patterns include passing `mmSDMA6_*` values into register read/write helpers, using `_BASE_IDX` to select the correct register aperture, and mapping queue families to SDMA software rings.

The common block supports engine-wide operations: loading or checking SDMA microcode, enabling/disabling the engine, configuring virtual memory context behavior, handling GPU IOV or VF state, controlling clock/power behavior, and collecting status or error information.

The GFX, PAGE, and RLC queue blocks provide the register interface for command submission paths. Ring buffer setup uses `RB_*` registers, indirect buffer submission uses `IB_*` registers, doorbell notification uses `DOORBELL` and `DOORBELL_OFFSET`, preemption uses `PREEMPT` and context-save address registers, and debugging/resume paths can inspect `STATUS`, `CONTEXT_STATUS`, `IB_SUB_REMAIN`, and `MIDCMD_*` state.

## Risks

The primary risk is silent hardware misprogramming if any offset or base index is wrong. A single incorrect macro can direct a register write to the wrong SDMA register or wrong block aperture, producing hangs, failed firmware setup, broken queue submission, bad preemption behavior, or misleading diagnostics.

The repeated queue layout reduces visual complexity but increases copy/paste or generation risk. If one queue family drifts from the others, generic code that treats GFX, PAGE, and RLC queues uniformly may operate correctly for some queues and fail for others. The regular `0x58` spacing from RLC0 through RLC7 is a useful consistency signal that should be preserved unless the hardware register specification says otherwise.

The file does not encode bit masks, access permissions, reset values, or sequencing requirements. Consumers must pair these offsets with the correct field definitions and hardware programming order. Reading this file alone is not enough to infer whether a register is safe to read, write, poll, or preserve across reset.

Generated headers are also vulnerable to version skew. The `sdma6_4_2_2` suffix implies ASIC-version specificity; using these offsets with a different SDMA6 revision could target incompatible addresses even when register names look similar.

## Test/Build Signals

This header should be validated primarily through compile-time inclusion and runtime hardware bring-up, not unit tests. Useful build signals include successful compilation of AMDGPU code that includes this header and absence of macro redefinition warnings from neighboring ASIC register headers.

Source-local consistency checks show that the file has 1,043 lines, 507 offset macros, and 507 `_BASE_IDX` macros. Every listed offset macro has a paired base-index macro in the same naming pattern, and every base-index macro observed in this file uses value `1`.

Runtime signals would come from SDMA firmware loading, ring initialization, command submission, VM/page queue behavior, doorbell writes, preemption/resume tests, and error/status collection on hardware that uses the `sdma6_4_2_2` register layout. Failures in those areas should prompt checking these offsets against the authoritative generated register source and companion bitfield headers.
