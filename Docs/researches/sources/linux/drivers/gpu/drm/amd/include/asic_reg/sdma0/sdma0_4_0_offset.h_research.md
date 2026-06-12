# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_offset.h

## Purpose

This generated AMDGPU register header maps SDMA0 hardware block version 4.0 symbolic register names to MMIO register offsets. It describes the `sdma0_sdma0dec` address block with base address `0x4980`, providing compile-time constants that driver code uses to address SDMA0 registers.

The file exports 259 register offset macros and 259 matching `_BASE_IDX` macros. The offsets cover common SDMA control/status registers and the per-context GFX, PAGE, RLC0, and RLC1 queue register windows.

## Important APIs/Data Structures

The public API is C preprocessor macros:

- Header guard: `_sdma0_4_0_OFFSET_HEADER`.
- Register offsets such as `mmSDMA0_UCODE_ADDR`, `mmSDMA0_CNTL`, `mmSDMA0_STATUS_REG`, `mmSDMA0_VERSION`, `mmSDMA0_GFX_RB_CNTL`, and `mmSDMA0_RLC1_MIDCMD_CNTL`.
- Base-index macros such as `mmSDMA0_UCODE_ADDR_BASE_IDX` and `mmSDMA0_RLC1_MIDCMD_CNTL_BASE_IDX`, all set to `0` in this file.
- Shared SDMA power-gating names: `mmSDMA_POWER_GATING`, `mmSDMA_PGFSM_CONFIG`, `mmSDMA_PGFSM_WRITE`, and `mmSDMA_PGFSM_READ`.

The register layout starts at offset `0x0000` for microcode address/data, continues through global controls and status registers, then places GFX context registers starting at `0x0080`, PAGE registers starting at `0x00e0`, RLC0 registers starting at `0x0140`, and RLC1 registers starting at `0x01a0`.

## Control Flow

There is no runtime control flow. The intended flow is compile-time substitution:

1. Driver code includes this header for SDMA0 4.0 ASIC support.
2. Register access helpers receive the macro value and base index.
3. The access layer combines the base address, register offset, and base index to read or write the correct MMIO register.

The file's ordering is structured like the hardware map, which helps generated users and humans correlate offsets with default values and field masks.

## Dependencies

This header has no C include dependencies. It depends on the AMDGPU register-access infrastructure understanding the `mm*` and `*_BASE_IDX` convention. It is semantically paired with `sdma0_4_0_default.h` for reset values and `sdma0_4_0_sh_mask.h` for bit fields.

The values are ASIC-version-specific. Some offsets in 4.0 have no corresponding names in the listed 4.1 offset header, such as `mmSDMA0_VF_ENABLE` and the PAGE context register block.

## Integration Points

The macros integrate with AMDGPU SDMA code that programs microcode, VM context, ring buffers, indirect buffers, doorbells, polling addresses, context save areas, mid-command state, performance counters, error logging, and power state controls. Register access wrappers can use `mmSDMA0_*` symbols without hard-coding numeric offsets.

The per-context windows are important integration points for queue setup and scheduling: GFX at `0x0080`, PAGE at `0x00e0`, RLC0 at `0x0140`, and RLC1 at `0x01a0`. Code that iterates or templates queue setup can rely on the repeated register naming pattern but must preserve the version-specific presence of the PAGE block.

## Risks

Offset drift is the primary risk. A wrong offset can make the driver write a valid value into the wrong hardware register, which can affect microcode loading, VM control, queue pointers, doorbells, power management, or interrupt/status handling. Because all offsets are simple constants, many mistakes compile cleanly.

Another risk is cross-version mixing. Using this 4.0 offset map with 4.1 default values, or with an incompatible mask header, can produce plausible but wrong register accesses. The presence of `mmSDMA0_PHASE2_QUANTUM` and PAGE queue registers in 4.0 but not in 4.1 is a concrete compatibility boundary.

## Test/Build Signals

Build validation comes from successful AMDGPU compilation and absence of missing macro references for SDMA 4.0 paths. Stronger static signals include checking that every offset macro has a matching `_BASE_IDX` macro and that default/mask files contain matching register names where applicable. Runtime validation should include SDMA ring tests, IB execution, doorbell updates, VM operations, GPU reset, suspend/resume, and register readback diagnostics on SDMA 4.0 hardware.
