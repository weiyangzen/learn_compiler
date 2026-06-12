# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_vi.h

## Purpose

`smu_ucode_xfer_vi.h` defines the Volcanic Islands SMU DRAM data table of contents for transferring firmware images and metadata to SMU-visible memory. It is a small ABI header for describing up to twelve firmware entries, their image locations, metadata locations, sizes, flags, and register-restore metadata counts.

Unlike the Carrizo task-list format, this file describes a flat array of `SMU_Entry` records under `SMU_DRAMData_TOC`.

## Important APIs and Data Structures

There are no functions. The data contract is:

- `SMU_DRAMData_TOC` with `structure_version`, `num_entries`, and `entry[SMU_MAX_ENTRIES]`.
- `SMU_Entry`, containing ucode `id`, `version`, image address high/low, metadata address high/low, image size, flags, and metadata register entry count.

The `SMU_Entry` field order changes under `__BIG_ENDIAN` for the paired 16-bit fields, preserving the firmware-visible word layout.

Important constants:

- `SMU_DRAMData_TOC_VERSION` is 1.
- `SMU_DIGEST_SIZE_BYTES` is 20, `SMU_FB_SIZE_BYTES` is 1 MiB, and `SMU_MAX_ENTRIES` is 12.
- Ucode IDs cover SMU, SDMA, CP, MEC jump tables, GMCON, RLC, IH register restore, VBIOS, miscellaneous metadata, signing key, RLC scratch/SRM regions, MEC storage, and VBIOS parameters.
- Mask constants cover the primary low-numbered ucode IDs.
- `UCODE_FLAG_UNHALT_MASK` marks entries that should cause an unhalt action.

## Control Flow

This header does not execute control flow, but it supports a simple firmware-loading sequence:

1. The driver builds an `SMU_DRAMData_TOC` in DRAM with version and entry count.
2. Each `SMU_Entry` points to a firmware image and optional metadata block using split 64-bit addresses.
3. The driver passes the TOC location to SMU firmware through the surrounding SMU manager/message path.
4. Firmware scans the entries, loads or interprets images by ID, applies metadata where present, and honors flags such as unhalt.

The table is bounded by `SMU_MAX_ENTRIES`, so the producer must choose which firmware components fit into the flat table for a given platform.

## Dependencies

The file depends on fixed-width integer types being available. It has no direct include.

It is coupled to VI-generation firmware IDs and to the host firmware-loading code that supplies image pointers, metadata pointers, version values, and register metadata counts.

The endian-specific declaration makes the layout dependent on the build target's `__BIG_ENDIAN` definition.

## Integration Points

The table integrates the kernel firmware loader with the SMU firmware boot path. Each entry maps a CGS/AMDGPU firmware component into an SMU-readable descriptor.

Metadata integration occurs through `meta_data_addr_high/low` and `num_register_entries`, especially for IH register restore and miscellaneous metadata.

VBIOS integration is represented by `UCODE_ID_VBIOS` and `UCODE_ID_VBIOS_PARAMETERS`, allowing firmware to consume board parameters along with executable ucode images.

## Risks

`SMU_MAX_ENTRIES` is smaller than the total number of declared ucode IDs. Producers must not assume every declared ID can be present simultaneously.

Address and size fields are raw. Bad high/low splitting, stale DMA addresses, or mismatched image sizes can make firmware read the wrong memory.

Only some ucode IDs have mask constants. Code that assumes every ID can be selected by a 32-bit mask must handle IDs greater than 31 separately or avoid masks for them.

Endian handling is limited to 16-bit field order inside `SMU_Entry`; any external serialization must preserve the same expectation.

## Test and Build Signals

Build signals include successful compilation of users on little- and big-endian targets and no structure field mismatch in firmware-loading code.

Runtime signals include successful SMU firmware loading, correct ucode version reporting, successful IH/register metadata restore, and no SMU boot or unhalt failures.

Validation should cover boundary cases for zero metadata address, maximum `num_entries`, entries without `UCODE_FLAG_UNHALT_MASK`, and firmware components with IDs outside the primary mask range.
