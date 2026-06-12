# Research: sources/linux/drivers/char/agp/backend.c

## Purpose
This file is the core AGPGART backend manager. It owns the global bridge list, backend acquisition/release API, generic bridge initialization/cleanup sequence, module reference management, and boot/module parameters that disable or relax AGP probing.

## Important APIs/data structures
- Global state:
  - `struct agp_bridge_data *agp_bridge`
  - `LIST_HEAD(agp_bridges)`
  - `struct agp_bridge_data *(*agp_find_bridge)(struct pci_dev *)`
- Public APIs:
  - `agp_backend_acquire()`
  - `agp_backend_release()`
  - `agp_alloc_bridge()`
  - `agp_put_bridge()`
  - `agp_add_bridge()`
  - `agp_remove_bridge()`
- Initialization helpers:
  - `agp_find_max()`
  - `agp_backend_initialize()`
  - `agp_backend_cleanup()`

## Control flow
- Chipset drivers allocate a bridge with `agp_alloc_bridge()`, fill driver/device fields, then call `agp_add_bridge()`.
- `agp_add_bridge()` checks `agp_off`, pins the chipset-driver module, runs `agp_backend_initialize()`, and adds the bridge to the global list.
- Backend initialization computes AGP memory limits, installs version info, optionally allocates a scratch page, asks the chipset driver to fetch the aperture size, creates the GATT table, allocates the key list, and calls the chipset-specific `configure()` callback.
- On removal, `agp_remove_bridge()` runs backend cleanup, deletes the bridge from the global list, and drops the chipset-driver module reference.
- External users can acquire and release a bridge through the exported backend acquire/release APIs.

## Dependencies
- Public AGP interfaces from `<linux/agp_backend.h>` and `<linux/agpgart.h>`.
- Private bridge definitions in `agp.h`.
- VM/vmalloc, PCI, misc, and module infrastructure.

## Integration points
- Every chipset-specific AGP driver in this subset depends on this file for lifecycle orchestration.
- The global `agp_bridge` shortcut supports legacy code paths that assume a primary bridge.
- Boot/module parameters `agp=off` and `agp=try_unsupported` interact with chipset-driver init logic.

## Risks
- The subsystem relies on global bridge state and legacy single-primary-bridge assumptions.
- Initialization/cleanup correctness depends on each chipset driver supplying a coherent callback set.
- The comment about vmalloc key-list contiguity highlights historical assumptions that may not be ideal but remain baked into the design.

## Test/build signals
- Built whenever `CONFIG_AGP` enables the AGPGART core.
- Link/export success for the public backend APIs is the build signal.
- Runtime signals include aperture logs from `agp_add_bridge()` and successful bridge acquisition by consumer drivers.
