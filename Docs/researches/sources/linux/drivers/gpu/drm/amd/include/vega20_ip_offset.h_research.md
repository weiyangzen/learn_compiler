# Research: sources/linux/drivers/gpu/drm/amd/include/vega20_ip_offset.h

## Purpose

This header defines Vega20 IP block base offsets for AMDGPU register access. It is a chip-specific offset map used by register headers and driver code to translate IP-relative register definitions into MMIO addresses for Vega20 hardware.

## Important APIs/data structures

- `MAX_INSTANCE` is `6`, and `MAX_SEGMENT` is `6`.
- `struct IP_BASE_INSTANCE` holds six segment offsets.
- `struct IP_BASE` holds six instances and is declared with `__maybe_unused`.
- Static `const struct IP_BASE` tables cover blocks such as `ATHUB_BASE`, `CLK_BASE`, `DCE_BASE`, `DF_BASE`, `FUSE_BASE`, `GC_BASE`, `HDP_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIO_BASE`, `OSSSYS_BASE`, `SDMA0_BASE`, `SDMA1_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, `UVD_BASE`, `VCE_BASE`, `XDMA_BASE`, and `RSMU_BASE`.
- Macro constants mirror table content through names like `CLK_BASE__INST0_SEG4`, `UVD_BASE__INST1_SEG1`, and `VCE_BASE__INST0_SEG0`.

## Control flow

The file has no runtime control flow. It contributes declarations and constants during preprocessing and compilation. Consumers select entries by name or by indexed access to the static `IP_BASE` tables.

## Dependencies

- Requires kernel-style definitions for `__maybe_unused`.
- Relies on register consumers using the same instance and segment dimensions as this file.
- Does not include other headers or call functions.

## Integration points

- Supports Vega20-specific register address construction across graphics, display, memory hub, SDMA, SMU-related, video, and fabric blocks.
- The comment on `VCE_BASE` says it is adjusted so `vce_4_1` can use `vce_4_0` offset header files; this is an explicit compatibility point for video encode code.
- `UVD_BASE` includes a second instance with segment 1 at `0x00009000`, unlike many zero-filled secondary instances.
- `CLK_BASE` carries six segment bases in instance 0, while most blocks are sparse.

## Risks

- The generic `IP_BASE` type names and `MAX_*` macros can conflict with other chip offset headers if multiple such headers are included together.
- Most absent instances are represented as zero, which is also a valid-looking base for some blocks such as `NBIO_BASE__INST0_SEG0`; consumers must know which IP and segment combinations are legal.
- The VCE compatibility adjustment intentionally differs from a commented raw offset; changing it without the video encode integration in mind can break `vce_4_1`.
- Table and macro duplication can drift if generated output is edited manually.

## Test/build signals

- Primary build signal is successful compilation of AMDGPU register consumers for Vega20.
- Static validation should compare each macro value with the corresponding `IP_BASE.instance[i].segment[j]` initializer.
- Hardware smoke signals include successful register access for Vega20 display, graphics, SDMA, UVD/VCE, MMHUB, and power-management paths that rely on these base addresses.
