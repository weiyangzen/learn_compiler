# Research: sources/linux/drivers/cxl/cxlpci.h

## Purpose

This header contains the PCI-specific CXL glue: register-block location types, CDAT-over-DOE response layouts, restricted-CXL-device helpers, and RAS setup hooks that the PCI transport and port code share.

## Important APIs/Data Structures

- `enum cxl_regloc_type` classifies register-block discovery targets such as component registers, virtualized blocks, memdev blocks, and PMU blocks.
- `struct cdat_header`, `struct cdat_entry_header`, `union cdat_data`, and `struct cdat_doe_rsp` describe the CDAT read-response format consumed when a port caches device locality data.
- `cxl_pci_flit_256()` and `is_cxl_restricted()` are the notable inline helpers for link-mode and RCD detection.
- Declarations for `read_cdat_data()`, `cxl_pci_setup_regs()`, and the optional RAS helpers connect this header to `pci.c` and `port.c`.

## Control Flow

At runtime, `pci.c` uses `cxl_pci_setup_regs()` with `enum cxl_regloc_type` to locate and map the correct device register blocks. `port.c` and PCI RAS code use the restricted-device and CDAT declarations to decide when to read DOE locality data and when to attach extra RAS handling.

## Dependencies

- PCI core types and capability helpers.
- Shared CXL topology definitions from `cxl.h`.
- Optional `CONFIG_CXL_RAS` support for the error-handling declarations.

## Integration Points

- `drivers/cxl/pci.c` consumes regloc typing and the setup prototype.
- `drivers/cxl/port.c` calls `read_cdat_data()` and conditionally enables RCD- and RAS-related behavior using the helpers declared here.

## Risks

- Misclassifying a register-block type leads to mapping the wrong BAR or DOE target.
- The restricted-device assumption is central for RCD topologies; if the predicate drifts from hardware reality, upstream-port discovery and sysfs exposure can break.

## Test/Build Signals

- Build signal: `pci.c` and `port.c` compile against the same regloc enum and CDAT layout definitions.
- Runtime signal: successful register mapping, CDAT caching, and optional RCD sysfs attribute exposure validate that the PCI-specific contracts are correct.

