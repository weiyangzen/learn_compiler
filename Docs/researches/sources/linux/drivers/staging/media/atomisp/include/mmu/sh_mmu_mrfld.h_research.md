# Research: sources/linux/drivers/staging/media/atomisp/include/mmu/sh_mmu_mrfld.h

## Purpose
This header declares the Merrifield Silicon Hive ISP MMU backend for atomisp. It exposes a hardware-specific `struct isp_mmu_client` instance named `sh_mmu_mrfld`.

## Important APIs and Data Structures
The only exported symbol is `extern struct isp_mmu_client sh_mmu_mrfld;`. The structure type comes from `isp_mmu.h` and provides the callbacks and PTE encoding needed by the generic ISP MMU layer.

## Control Flow
There is no executable flow in this header. Generic MMU/HMM initialization code includes this header, passes `&sh_mmu_mrfld` to `isp_mmu_init()`, and then common map/unmap code calls the backend's page-directory, PTE conversion, and TLB flush callbacks.

## Dependencies
It depends on `struct isp_mmu_client` being declared by `isp_mmu.h` before use in compilation units. The actual backend implementation must define `sh_mmu_mrfld` exactly once.

## Integration Points
This file connects Merrifield-specific MMU behavior to the generic atomisp MMU interface. HMM BO device initialization can use this client to map ISP-visible buffers into the hardware address space for Merrifield platforms.

## Risks
Because this header only has an `extern`, link errors appear if the backend object is not built with users of the symbol. Any mismatch between the Merrifield PTE/TLB behavior and the generic `isp_mmu` expectations will surface only at runtime. Include order matters unless consumers include `isp_mmu.h` first or an implementation header provides the type.

## Test and Build Signals
Build signals include successful linking of exactly one `sh_mmu_mrfld` definition with all users. Runtime signals include successful `isp_mmu_init()` using the Merrifield client, correct PTE conversion, valid page-directory base setup, and working TLB flushes after HMM mappings change.
