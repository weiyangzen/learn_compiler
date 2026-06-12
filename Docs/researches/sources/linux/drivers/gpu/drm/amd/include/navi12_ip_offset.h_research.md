# Research: sources/linux/drivers/gpu/drm/amd/include/navi12_ip_offset.h

## Purpose

`navi12_ip_offset.h` provides ASIC-specific IP base offsets for Navi 12 AMDGPU hardware. It maps each supported hardware block to one or more MMIO base segments, both as indexed `IP_BASE` tables and as individual preprocessor constants.

Compared with the Navi 10 map, Navi 12 uses a wider instance model and includes additional external or SoC-style apertures with `0x024...`, `0x044...`, `0x05b...`, and similar high base addresses.

## Important APIs and Data Structures

The local data shape is:

- `MAX_INSTANCE` is `7`.
- `MAX_SEGMENT` is `5`.
- `struct IP_BASE_INSTANCE` wraps `unsigned int segment[MAX_SEGMENT]`.
- `struct IP_BASE` wraps `struct IP_BASE_INSTANCE instance[MAX_INSTANCE]` and is annotated `__maybe_unused`.

The static `IP_BASE` objects cover `ATHUB_BASE`, `CLK_BASE`, `DF_BASE`, `DIO_BASE`, `DMU_BASE`, `DPCS_BASE`, `FUSE_BASE`, `GC_BASE`, `HDA_BASE`, `HDP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIF0_BASE`, `OSSSYS_BASE`, `PCIE0_BASE`, `SDMA_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, `USB0_BASE`, and `UVD0_BASE`.

The macro surface follows `<BLOCK>_BASE__INST<n>_SEG<m>`. Notable populated multi-instance areas include `CLK_BASE`, `SDMA_BASE`, and `UMC_BASE`; most other blocks populate instance zero only.

## Control Flow

The header has no functions or branches. The effective lookup flow is:

1. Select a block-specific table or macro.
2. Select an instance from `0` through `6`.
3. Select a segment from `0` through `4`.
4. Combine the base offset with a block-local register offset in external code.

The static table initializers and macro constants are duplicate representations of the same register base data. The indexed representation supports generic code; the macros support generated register definitions and direct compile-time address composition.

## Dependencies

The header assumes the including environment provides `__maybe_unused`. It does not include standard or Linux headers directly.

It depends conceptually on AMDGPU register definition headers and MMIO helpers that know the per-register offsets under each IP block. Its generic identifiers are shared with related ASIC offset headers, so consumers should include only the matching ASIC map in a translation unit unless guarded by generation conventions.

## Integration Points

This file integrates with Navi 12 initialization, register access, debug, and power-management paths that need block base offsets. It identifies Navi 12 naming for NBIO as `NBIF0_BASE`, video decode as `UVD0_BASE`, and display-related base groups as `DMU_BASE` and `DPCS_BASE`.

`PCIE0_BASE`, `USB0_BASE`, and `HDA_BASE` indicate integration with PCIe, USB, and audio register apertures. `MP0_BASE` and `MP1_BASE` feed firmware and system-management access paths, while `UMC_BASE` has several populated memory-controller instances.

## Risks

Incorrect offsets are high impact because they can redirect MMIO traffic to the wrong hardware block. Multi-segment and multi-instance blocks increase the chance of using a valid constant with the wrong instance or segment.

`navi12_ip_offset.h` and `navi14_ip_offset.h` are structurally very similar but not identical; copying code between ASICs without verifying values can preserve compile success while breaking runtime behavior. The generic type and object names also make accidental simultaneous inclusion of multiple ASIC offset headers risky.

## Test and Build Signals

Build signals include successful compilation of Navi 12 AMDGPU register users without redefinition errors and without missing `__maybe_unused`. Runtime signals include stable MMIO reads from GC, SMUIO, THM, UMC, SDMA, PCIe, USB, and UVD blocks on Navi 12 hardware.

There is no direct test harness in the file. Validation should focus on register-level smoke tests, firmware bring-up, memory-controller enumeration, and display or media paths that depend on the populated base tables.
