# Research: sources/linux/drivers/nvdimm/label.h

## Purpose

This header defines the persistent namespace label formats and constants used by libnvdimm. It covers namespace index blocks, EFI labels, CXL region/namespace labels, label UUID/GUID constants, and the public label-management API consumed by DIMM and namespace code.

## Important APIs/Data Structures

- Constants define index signature length/alignment, label UUID/name lengths, label flags, BTT info constants, minimum label area size, and label ID size.
- `struct nd_namespace_index` describes the active/free slot bitmap and the two-index copy-on-write scheme.
- `struct nvdimm_efi_label` is the EFI namespace label layout, including optional fields gated by label version.
- `struct nvdimm_cxl_label` and `struct cxl_region_label` define CXL namespace and region labels.
- `struct nd_namespace_label` is a union wrapper over EFI and CXL namespace labels.
- `struct nd_label_id` stores the resource name used for DPA allocations, such as `pmem-<uuid>`.
- Declared APIs include `nd_label_data_init()`, `sizeof_namespace_index()`, active-label iteration, slot allocation/freeing, and pmem label updates.

## Control Flow

- DIMM probe reads label data into memory, then code in `label.c` validates `struct nd_namespace_index` and accesses `struct nd_namespace_label` slots.
- Namespace provisioning updates labels by mutating the next index bitmap, writing labels, then committing a new namespace index.
- Claim-class information is stored in EFI abstraction GUID fields or CXL abstraction UUID fields using constants from this header.

## Dependencies

- Includes NVDIMM ioctl, size, UUID, and I/O type headers.
- Depends on shared accessors in `nd.h` to abstract EFI vs CXL field differences.
- Persistent layout consumers in `label.c`, `namespace_devs.c`, and `dimm.c` rely on exact structure sizes and field ordering.

## Integration Points

- `label.c` is the direct implementation user of all declarations here.
- `namespace_devs.c` uses active labels and `nd_label_id` names to build namespace devices and DPA extents.
- `dimm_devs.c` uses label slot counts and label update state for sysfs reporting.
- BTT/PFN/DAX probing uses claim classes derived from abstraction GUID/UUID values defined here.

## Risks

- These structures encode persistent media ABI; changing layout, packing, or constants breaks compatibility.
- EFI labels have version-dependent optional fields; callers must gate field access through helper logic.
- CXL labels store UUID values where EFI stores GUIDs for similar concepts, so direct field sharing is unsafe.
- Index free bitmap bits beyond `nslot` must remain zero; bitmap initialization must preserve this invariant.

## Test/Build Signals

- Compile-time layout assumptions are indirectly tested by label validation and checksum routines.
- Label-area tests should cover minimum label area sizing, index alignment, free bitmap boundaries, and both EFI/CXL label formats.
- Namespace tests should confirm label flags and claim-class UUID/GUID values round-trip through sysfs changes.
