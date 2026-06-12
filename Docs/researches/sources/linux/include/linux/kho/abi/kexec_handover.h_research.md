# Research: sources/linux/include/linux/kho/abi/kexec_handover.h

## Purpose
This header defines the stable Kexec Handover ABI used to pass preserved memory and subsystem blobs from one kernel to the next through an FDT plus physical-address-backed serialized structures.

## Important APIs/Data Structures
FDT constants include `KHO_FDT_COMPATIBLE`, `KHO_FDT_MEMORY_MAP_PROP_NAME`, `KHO_SUB_TREE_PROP_NAME`, and `KHO_SUB_TREE_SIZE_PROP_NAME`. Serializable pointer helpers are `DECLARE_KHOSER_PTR`, `KHOSER_STORE_PTR`, and `KHOSER_LOAD_PTR`.
Vmalloc preservation uses `struct kho_vmalloc_hdr`, `struct kho_vmalloc_chunk`, and `struct kho_vmalloc`; chunks are page-sized and contain a linked list of physical page addresses. Preserved-memory tracking uses `enum kho_radix_consts`, `struct kho_radix_node`, and `struct kho_radix_leaf`.

## Control Flow
The old kernel builds a KHO FDT root, records the preserved memory map, and adds subnodes for subsystem blobs with physical addresses and sizes. Vmalloc regions are serialized as a descriptor plus linked chunks of physical pages. The new kernel parses the FDT, converts stored physical addresses back into virtual pointers, and reconstructs preserved state.

## Dependencies
The header depends on bit helpers, integer log2/math helpers, Linux types, page constants, bitmap support, and physical/virtual address conversion macros supplied by the kernel/architecture.

## Integration Points
It is the ABI foundation for KHO users such as memfd, memblock, live update, metadata, and the KHO radix tree. Subsystems register preserved data via FDT subnodes while sharing the root compatibility version.

## Risks
Any structural, property-name, or compatible-string change is ABI-breaking unless the version is bumped. Serializable pointers must only reference memory preserved across handover. Physical address chunks must be complete and page-sized or restoration may mis-map vmalloc state.

## Test/Build Signals
Tests should validate FDT property names, same-version handover, vmalloc chunk page size static assertion, pointer store/load behavior, radix depth constants for target page size, and rejection of incompatible KHO versions.
