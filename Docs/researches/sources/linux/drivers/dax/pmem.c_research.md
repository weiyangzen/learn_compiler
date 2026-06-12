# Research: sources/linux/drivers/dax/pmem.c

## Purpose

This file bridges libnvdimm PMEM namespaces into the DAX bus. It interprets the PMEM namespace’s PFN metadata, reserves the namespace metadata area, creates a static dax region for the data portion, and publishes a corresponding devdax instance.

## Important APIs/Data Structures

- `__dax_pmem_probe()` performs the actual namespace-to-devdax translation.
- `dax_pmem_probe()` is the thin wrapper used by the driver core.
- `struct nd_device_driver dax_pmem_driver` binds to `ND_DEVICE_DAX_PMEM`.
- The file relies on `struct nd_pfn_sb`, `struct dev_pagemap`, `struct nd_namespace_io`, and `struct dev_dax_data`.

## Control Flow

- Probe resolves the namespace via `nvdimm_namespace_common_probe()`, temporarily enables it to read PFN metadata, and calls `nvdimm_setup_pfn()` to produce the base pgmap information.
- It reserves the metadata portion of the namespace, parses the namespace name to derive region and device ids, shifts the usable range to the data offset, allocates a static dax region, and finally creates the devdax instance with the prebuilt pgmap.

## Dependencies

- Libnvdimm internals from `../nvdimm/pfn.h` and `../nvdimm/nd.h`.
- DAX bus core from `bus.h`.

## Integration Points

- Consumes libnvdimm PMEM namespace devices and produces devdax devices for the generic DAX bus.
- The resulting devdax may later bind to `device.c`, `fsdev.c`, or `kmem.c`.

## Risks

- The file depends on correct PFN metadata parsing and on the namespace naming convention (`namespace<region>.<id>`); either assumption failing breaks devdax identity or layout.
- Only the metadata area is reserved here; the data span is expected to be reserved later by the devdax binding driver, so probe ordering matters.

## Test/Build Signals

- Build signal: depends on libnvdimm PMEM support and the DAX bus.
- Runtime signal: creation of stable devdax devices for PMEM namespaces, with metadata excluded and proper alignment from the PFN superblock, validates the translation.

