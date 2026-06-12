# Research: sources/linux/arch/powerpc/platforms/pseries/hotplug-memory.c

## Purpose
This file implements pSeries memory DLPAR and memory hotplug. It can hot-add or hot-remove logical memory blocks (LMBs), update associativity metadata used for NUMA placement, track DRC ownership, and synchronize device-tree and `drmem` state as memory topology changes.

## Important APIs/data structures
The code operates mainly on `struct drmem_lmb` records from `drmem_info`. Important helpers include `update_lmb_associativity_index()`, `dlpar_add_lmb()`, `dlpar_remove_lmb()`, `dlpar_memory_add_by_count()/by_index()/by_ic()`, `dlpar_memory_remove_by_count()/by_index()/by_ic()`, and `dlpar_memory()`. It also uses `struct memory_block` lookups and OF property cloning/updating for associativity arrays.

## Control flow
Memory add first validates the target LMB range, acquires each DRC, updates or extends the dynamic reconfiguration memory associativity lookup arrays, chooses a NUMA node, calls `__add_memory()`, and then onlines the resulting memory block. Removal verifies removability, offlines the memory block, removes it from the hotplug core, updates `memblock`, invalidates associativity metadata, and clears assigned state. Count- and indexed-count-based operations reserve intermediate state so partial failures can be rolled back. After any successful DLPAR memory operation, `drmem_update_dt()` refreshes device-tree-backed memory metadata.

## Dependencies
This file depends on Linux memory hotplug core, `memblock`, OF dynamic reconfiguration, pSeries DLPAR helpers, `drmem` metadata management, NUMA distance helpers, and optional fadump exclusions for hot-remove safety.

## Integration points
`dlpar.c` routes memory DLPAR error logs here. OF reconfiguration events are also mirrored into `memblock` updates through the registered notifier. Generic memory block online/offline semantics are central to the implementation.

## Risks
This is a rollback-heavy hotplug path where Linux memory state, firmware DRC state, OF properties, and `drmem` metadata must stay synchronized. Failing partway through add/remove can leave reservation markers or DRC state needing repair. Removal safety depends on `device_offline()` and fadump constraints, so operator-visible failures are expected in some topologies.

## Test/build signals
`machine_device_initcall(pseries, pseries_memory_hotplug_init)` enables the notifier on LPAR systems. Runtime validation includes successful `dlpar_memory()` operations for count, index, and indexed-count modes, correct online/offline status of `memory_block` devices, and matching updates in `drmem`/device-tree state after hotplug.
