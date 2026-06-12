# Research: sources/linux/drivers/misc/ocxl/ocxl_internal.h

## Purpose
Defines OCXL-private data structures and cross-file function contracts used by the generic OCXL driver implementation.

## Important APIs/Data Structures
Important structures are `struct ocxl_fn`, `struct ocxl_file_info`, `struct ocxl_afu`, `struct ocxl_context`, `struct ocxl_xsl_error`, and `struct ocxl_process_element`. It declares file registration, PASID/ACTAG allocation, configuration accessors, link PE update, context mmap/detach, sysfs registration, and AFU IRQ helpers.

## Control Flow
This header has no runtime control flow, but it defines ownership paths: PCI probe creates an `ocxl_fn`, AFUs are registered as file devices, contexts bind PASIDs and IRQ IDs, and link code consumes `ocxl_process_element` layout for SPA entries.

## Dependencies
Depends on Linux PCI, character-device, list, and public `misc/ocxl.h` interfaces. Several declarations are implemented in files outside this work item, so this file is the local boundary between the listed subset and the rest of the OCXL subsystem.

## Integration Points
`pci.c`, `sysfs.c`, `pasid.c`, `mmio.c`, `main.c`, and `link.c` all share these definitions. External AFU drivers see public OCXL APIs, while this header keeps common internal state private to the subsystem.

## Risks
`struct ocxl_process_element` must remain 128 bytes and match hardware SPA layout. Refcounting fields, context status, `idr` containers, and MMIO pointers are shared across files, so changing this header has broad lifetime and ABI implications inside the driver.

## Test/Build Signals
Primary signal is compile-time consistency across the OCXL objects. The `BUILD_BUG_ON()` in `link.c` indirectly validates the process-element size contract.
