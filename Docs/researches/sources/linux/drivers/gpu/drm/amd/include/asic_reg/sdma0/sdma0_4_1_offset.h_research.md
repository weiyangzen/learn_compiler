# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_1_offset.h

## Purpose

This generated AMDGPU register header maps SDMA0 hardware block version 4.1 symbolic register names to MMIO register offsets. It describes the `sdma0_sdma0dec` address block at base address `0x4980` and gives driver code the compile-time constants needed to read and write SDMA0 4.1 registers.

The file exports 215 register offset macros and 215 matching `_BASE_IDX` macros. It covers common SDMA0 registers and GFX, RLC0, and RLC1 context windows.

## Important APIs/Data Structures

The public API is C preprocessor macros:

- Header guard: `_sdma0_4_1_OFFSET_HEADER`.
- Register offsets such as `mmSDMA0_UCODE_ADDR`, `mmSDMA0_VM_CNTL`, `mmSDMA0_POWER_CNTL`, `mmSDMA0_VERSION`, `mmSDMA0_GFX_RB_CNTL`, `mmSDMA0_RLC0_RB_CNTL`, and `mmSDMA0_RLC1_MIDCMD_CNTL`.
- Base-index macros such as `mmSDMA0_UCODE_ADDR_BASE_IDX` and `mmSDMA0_RLC1_MIDCMD_CNTL_BASE_IDX`, all set to `0`.
- Shared SDMA power-gating register names: `mmSDMA_POWER_GATING`, `mmSDMA_PGFSM_CONFIG`, `mmSDMA_PGFSM_WRITE`, and `mmSDMA_PGFSM_READ`.

The offset map starts with microcode and VM registers at `0x0000` through the common register range, places the GFX context window at `0x0080`, RLC0 at `0x0140`, and RLC1 at `0x01a0`. Compared with the listed 4.0 offset header, this 4.1 header omits `mmSDMA0_VF_ENABLE`, `mmSDMA0_PHASE2_QUANTUM`, and the PAGE context window.

## Control Flow

There is no executable control flow. Driver code uses these macros through the preprocessor:

1. ASIC-specific code includes the SDMA 4.1 offset header.
2. Register access helpers receive an `mmSDMA0_*` offset and its `_BASE_IDX`.
3. The helper computes the final register address from the SDMA base and offset, then performs the MMIO access.

The ordered macro list mirrors the hardware map and supports visual comparison with companion default headers.

## Dependencies

This header has no direct include dependencies. It depends on the AMDGPU register access layer's `mm*` naming and `_BASE_IDX` conventions. It is semantically paired with `sdma0_4_1_default.h` and any matching SDMA 4.1 field mask header used elsewhere.

Using 4.0 field or default data with this offset map is unsafe because the register surface and some semantics differ.

## Integration Points

The macros integrate with SDMA 4.1 support for microcode upload, VM context control, ring and indirect-buffer programming, write pointer polling, doorbell handling, context save area addresses, mid-command/preemption state, performance counters, error logging, UTCL1 state, and power-management registers.

The GFX, RLC0, and RLC1 repeated windows allow shared queue setup code to address analogous registers in different contexts. The lack of PAGE queue offsets is itself an integration contract: code paths that use PAGE-register symbols must be version-gated or excluded for this header.

## Risks

Wrong offsets are high impact because register writes can target unintended hardware state while still compiling successfully. Cross-version mistakes are a concrete risk: SDMA 4.1 has fewer macros than the listed 4.0 offset header, and missing PAGE/VF/PHASE2 symbols indicate that shared SDMA 4.x code cannot assume one uniform register map.

Since every `_BASE_IDX` is `0`, consumers may accidentally overlook future or other-block headers where base indexing differs. The value is still part of the register access contract and should be preserved.

## Test/Build Signals

Build signals include successful preprocessing and compilation of SDMA 4.1 AMDGPU code. Static validation can check that each register offset has exactly one matching `_BASE_IDX` macro and that offset names align with `sdma0_4_1_default.h`. Runtime validation should include SDMA ring bring-up, IB execution, VM operations, doorbell and write-pointer polling behavior, reset/suspend-resume, and register dump comparisons on SDMA 4.1 hardware.
