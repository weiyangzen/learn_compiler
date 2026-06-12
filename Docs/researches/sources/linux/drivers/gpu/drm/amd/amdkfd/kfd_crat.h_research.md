# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_crat.h

## Purpose

`kfd_crat.h` defines the packed Component Resource Association Table structures and constants used by KFD to parse ACPI CRAT data and build virtual CRAT images. It is the local ABI description for CRAT headers, subtype records, flag bits, IO-link types, and the small GPU cache-info abstraction consumed by `kfd_crat.c`.

## Important APIs/Data Structures

- `CRAT_SIGNATURE`, OEM length constants, and `struct crat_header` define the table header.
- `COMPUTE_UNIT_CPU` and `COMPUTE_UNIT_GPU` select virtual CRAT creation modes.
- Subtype constants cover compute-unit, memory, cache, TLB, CCOMPUTE, and IO-link affinity records.
- `CRAT_SIBLINGMAP_SIZE` is fixed at 32 with an ABI warning not to change it.
- Packed subtype structs include `crat_subtype_computeunit`, `crat_subtype_memory`, `crat_subtype_cache`, `crat_subtype_tlb`, `crat_subtype_ccompute`, `crat_subtype_iolink`, and `crat_subtype_generic`.
- Flag defines describe enabled/hotplug/presence bits, cache/TLB type bits, IO-link properties, and reserved masks.
- IO-link type defines include PCIe, HyperTransport, QPI, XGMI, Ethernet RDMA, and other enumerants.
- `struct kfd_gpu_cache_info` is the driver-internal cache descriptor returned by `kfd_get_gpu_cache_info()`.
- Public declarations expose `kfd_get_gpu_cache_info`, `kfd_destroy_crat_image`, `kfd_parse_crat_table`, and `kfd_create_crat_image_virtual`.

## Control Flow

This header has no runtime control flow. Its definitions are consumed by CRAT parsing and construction code. `#pragma pack(1)` ensures the C structs match byte-packed firmware/virtual CRAT layout. The generic subtype header lets parser code inspect `type`, `length`, and `flags` before casting to a subtype-specific structure. Virtual CRAT creation fills these same structures in memory before passing them back into the parser.

## Dependencies

The header depends only on `linux/types.h` for fixed-width integer types and forward-declares `struct kfd_node`. Its declarations depend conceptually on Linux list heads through `kfd_parse_crat_table()` but do not include list headers directly in this file.

## Integration Points

- `kfd_crat.c` uses every subtype layout and flag family to parse and generate CRAT data.
- Topology code receives the parsed output through `struct kfd_topology_device` lists.
- AMDGPU/KFD device discovery calls the declared CRAT image creation and destruction functions.
- User-visible topology properties indirectly depend on these packed layouts and constants.

## Risks

- Layout changes are high risk because CRAT tables are firmware-like binary structures; changing packing, field order, field width, or sibling map size can break parsing and ABI assumptions.
- Some flag definitions share the same low bit as `CRAT_SUBTYPE_FLAGS_ENABLED` because subtype-specific structs embed the generic header fields; code must interpret flags in the right context.
- Reserved masks document unsupported bits but do not enforce validation by themselves.
- `crat_subtype_iolink` places `weight_xgmi` after a reserved array, so size and packing assumptions matter for both parser and virtual-table generator.

## Test/Build Signals

- Compile-time coverage comes from all consumers including `kfd_crat.c`; structure layout regressions are best caught with size/offset assertions or parser fixtures.
- Virtual CRAT tests should validate `length` fields against `sizeof(struct crat_subtype_*)`.
- Parser tests should exercise each subtype constant and confirm reserved or unsupported subtype handling remains nonfatal.
- ABI-sensitive review should specifically check `CRAT_SIBLINGMAP_SIZE`, `#pragma pack`, public function signatures, and CRAT flag values.
