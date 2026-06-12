# Research: sources/linux/drivers/gpu/drm/amd/include/renoir_ip_offset.h

## Purpose

`renoir_ip_offset.h` defines AMDGPU IP base offsets for Renoir APU hardware. Like the Navi offset headers, it maps block names, instance numbers, and segment numbers to MMIO base offsets, but the block list reflects the APU-oriented Renoir integration with audio, ISP, IOHC, L2IMU, and other SoC apertures.

The file is generated-style data used by register access code, not executable driver logic.

## Important APIs and Data Structures

The local definitions are:

- `MAX_INSTANCE` is `7`.
- `MAX_SEGMENT` is `5`.
- `struct IP_BASE_INSTANCE` contains `unsigned int segment[MAX_SEGMENT]`.
- `struct IP_BASE` contains `struct IP_BASE_INSTANCE instance[MAX_INSTANCE]` and is marked `__maybe_unused`.

Static base tables include `ACP_BASE`, `ATHUB_BASE`, `CLK_BASE`, `DBGU_IO0_BASE`, `DF_BASE`, `DIO_BASE`, `DMU_BASE`, `DPCS_BASE`, `FUSE_BASE`, `GC_BASE`, `HDA_BASE`, `HDP_BASE`, `IOHC0_BASE`, `ISP_BASE`, `L2IMU0_BASE`, `MMHUB_BASE`, `MP0_BASE`, `MP1_BASE`, `NBIF0_BASE`, `DCN_BASE`, `OSSSYS_BASE`, `PCIE0_BASE`, `SDMA0_BASE`, `SMUIO_BASE`, `THM_BASE`, `UMC_BASE`, `USB0_BASE`, and `UVD0_BASE`.

The macro API mirrors every table slot with names like `ACP_BASE__INST0_SEG0`, `GC_BASE__INST0_SEG2`, `MP1_BASE__INST0_SEG4`, and `UMC_BASE__INST1_SEG1`.

## Control Flow

The file has no functions or branches. Consumers use the constants through a simple address composition pattern:

1. Pick the Renoir block matching the register header.
2. Choose the instance and segment for that block.
3. Add the base to a register-specific offset.
4. Use the result with AMDGPU's MMIO read/write helpers outside this file.

The table initializers and macros are parallel representations of the same address data. Most nonzero base values are in instance zero, with notable multi-instance use in `UMC_BASE`.

## Dependencies

The file requires the surrounding kernel or driver build to define `__maybe_unused`. It has no include directives and uses only C integer constants.

It is coupled to Renoir-specific generated register headers and to AMDGPU code that knows how to choose the correct ASIC offset map. Because it defines generic names such as `GC_BASE` and `struct IP_BASE`, it is not designed for uncontrolled inclusion beside other ASIC offset maps in the same translation unit.

## Integration Points

The block list shows Renoir integration across GPU, display, memory, firmware, and APU system components. `ACP_BASE` and `HDA_BASE` support audio paths; `ISP_BASE` maps the image signal processor; `IOHC0_BASE`, `DBGU_IO0_BASE`, and `L2IMU0_BASE` cover SoC-level infrastructure; `DCN_BASE`, `DMU_BASE`, and `DPCS_BASE` support display; `MP0_BASE` and `MP1_BASE` support firmware and management processors; `SDMA0_BASE`, `GC_BASE`, `MMHUB_BASE`, and `UMC_BASE` support graphics and memory access.

Generated register definitions and common register access helpers can use the same indexed `IP_BASE` shape as the Navi headers while selecting the Renoir-specific block set and values.

## Risks

The biggest risk is treating Renoir like a discrete Navi GPU. Some block names and bases differ, for example Renoir has `ACP_BASE`, `ISP_BASE`, `IOHC0_BASE`, `L2IMU0_BASE`, and `SDMA0_BASE`, while other headers may use different block names or segment ordering.

Incorrect base offsets can break early hardware initialization, firmware communication, display setup, audio, USB, or power-management reads. Zero-filled absent entries require consumers to avoid blindly iterating every slot as a valid aperture.

The `DCN_BASE` initializer is shorter than the full `MAX_INSTANCE` count but is valid C aggregate initialization; readers should understand that missing trailing instances are zero-initialized.

## Test and Build Signals

Build validation should compile Renoir AMDGPU users without macro/type conflicts and without missing `__maybe_unused`. Runtime validation should include smoke reads from GC, DCN, MMHUB, SMUIO, THM, MP0/MP1, ACP/HDA, USB, and UVD blocks on Renoir hardware.

Because the header is data-only, syntax and inclusion checks are necessary but insufficient. The decisive signals are hardware bring-up, display/audio/media initialization, and stable register access through the Renoir-specific paths.
