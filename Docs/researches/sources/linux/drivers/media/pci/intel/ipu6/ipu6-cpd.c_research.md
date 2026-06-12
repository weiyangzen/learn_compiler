# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-cpd.c

## Purpose
This file validates IPU6 CPD firmware containers and builds the firmware package directory passed to hardware/CSE. It parses manifest, metadata, and module-data entries and creates a DMA-visible package-directory blob.

## Important APIs/data structures
Public APIs are `ipu6_cpd_validate_cpd_file()`, `ipu6_cpd_create_pkg_dir()`, and `ipu6_cpd_free_pkg_dir()`. Internal helpers find CPD entries, validate CPD bounds, validate metadata/moduledata, read component IDs/versions, and parse module data into package-directory entries. It uses `struct ipu6_cpd_hdr`, `struct ipu6_cpd_ent`, metadata/component structures from `ipu6-cpd.h`, and `struct ipu6_bus_device` fields for firmware SG and package-directory DMA state.

## Control flow
Validation first checks generic CPD entry bounds, then verifies the CPD magic marker, manifest size, metadata extension type/image type/size alignment, and moduledata header plus nested CPD bounds. Package-directory creation reads manifest and metadata sizes, allocates a DMA buffer through `ipu6_dma_alloc()`, parses module data entries into address/type/version/size qwords, copies manifest and metadata after the directory header area, and flushes the buffer for device use. Freeing releases the same DMA allocation.

## Dependencies
It depends on Linux bitfield/bits, DMA mapping, math64, sizes, and local IPU6 bus, CPD, and DMA helpers. It relies on `isp->cpd_metadata_cmpnt_size` to distinguish IPU6 and IPU6SE metadata component layouts.

## Integration points
Firmware loading paths validate CPD files before mapping/authentication. Buttress authentication later consumes `adev->pkg_dir_dma_addr` as the firmware source base in secure mode. The package-directory allocation uses the IPU6 DMA/MMU layer, not generic coherent DMA.

## Risks
Bounds checking is central: malformed offsets, lengths, component counts, or metadata component sizes can otherwise produce invalid DMA-visible package entries. `ipu6_cpd_create_pkg_dir()` assumes `adev->fw_sgt.sgl` has already been mapped and that `src` points to the validated CPD file. The package-directory format packs fields into qwords; ID/version/size limits must match firmware expectations.

## Test/build signals
Build signals are successful compilation with CPD layout structures and DMA helpers. Runtime signals include accepting valid firmware, rejecting malformed CPD metadata/moduledata, creating a nonzero `pkg_dir_dma_addr`, and successful downstream buttress authentication.
