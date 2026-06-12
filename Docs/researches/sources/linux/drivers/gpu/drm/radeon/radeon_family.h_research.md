# Research: sources/linux/drivers/gpu/drm/radeon/radeon_family.h

## Purpose
`radeon_family.h` defines the common Radeon chip-family enumeration and per-device flag bits used by PCI IDs and both KMS/non-KMS driver code. It is the compact contract that lets PCI driver data encode the ASIC family and hardware capabilities.

## Important APIs and Data Structures
- `enum radeon_family` lists chip families from `CHIP_R100` through `CHIP_MULLINS`, ending with `CHIP_LAST`.
- `enum radeon_chip_flags` defines masks and flags packed into driver data: `RADEON_FAMILY_MASK`, `RADEON_FLAGS_MASK`, mobility, IGP, single CRTC, AGP, HiZ, PCIe, new memmap, PCI, IGPGART, and PX.
- The file is guarded by `RADEON_FAMILY_H`.

## Control Flow
There is no executable control flow. Runtime code masks PCI ID driver data with `RADEON_FAMILY_MASK` to select the family and tests the high flag bits to choose AGP/PCIe/IGP/PX/mobility behavior.

## Dependencies
This header has no includes and no external dependencies. Its values must remain synchronized with PCI ID table encodings and array ordering in files such as `radeon_device.c`, which uses family indexes for names.

## Integration Points
`radeon_drv.h` includes this header, making family and flag definitions available to the top-level driver. `radeon_drv.c` uses the family to decide Radeon vs AMDGPU support for SI/CIK. `radeon_device.c`, `radeon_display.c`, `radeon_encoders.c`, GART, GEM, and fence paths use family comparisons and flags for generation-specific behavior.

## Risks
Enum ordering is ABI-like inside the driver because PCI ID data and `radeon_family_name[]` depend on it. Adding or reordering families without updating name arrays, support policy, and ASIC macros can misidentify hardware. Flag-bit overlap with `RADEON_FAMILY_MASK` would corrupt family extraction.

## Test and Build Signals
Build signal is broad because almost every Radeon file includes these definitions. Runtime signals include correct family name in initialization logs, correct SI/CIK support selection, correct generation-specific code paths, and no array-index warnings or mismatches involving `CHIP_LAST`.
