# Research: sources/linux/drivers/nvdimm/pmem.h

## Purpose
`pmem.h` defines the shared persistent-memory device state used by `pmem.c` and testing overrides.

## Important APIs/Data Structures
- `struct pmem_device` captures the physical base, data offset, virtual mapping, size, PFN padding, badblocks state, DAX device, gendisk, and `dev_pagemap`.
- `__pmem_direct_access()` is declared for the main driver and a strong test override.
- `test_and_clear_pmem_poison()` abstracts memory-failure support.

## Control Flow
The header has only inline conditional behavior. With `CONFIG_MEMORY_FAILURE`, poison state is cleared through `TestClearPageHWPoison()`; otherwise the helper always reports no poison.

## Dependencies
It depends on page flags, badblocks, memremap, filesystem types, and DAX access-mode declarations.

## Integration Points
`pmem.c` owns the real implementation and uses the structure throughout block and DAX paths. `tools/testing/nvdimm` can override `__pmem_direct_access()` as noted in the source.

## Risks
`struct pmem_device` fields are tightly coupled to pmem I/O, DAX, and badblocks lifetime rules. Mismanaging `data_offset` or `pfn_pad` would expose metadata as user capacity or corrupt DAX mappings.

## Test/Build Signals
Compile coverage comes through `pmem.c`. Runtime signals include DAX direct-access behavior, memory-failure poison clearing, and nvdimm test module overrides.
