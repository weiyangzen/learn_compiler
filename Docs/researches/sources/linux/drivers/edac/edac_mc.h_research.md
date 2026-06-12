# Research: sources/linux/drivers/edac/edac_mc.h

## Purpose
This header exposes the public API and shared definitions for the EDAC memory-controller core. It is the contract that low-level MC drivers use to allocate/register controllers, report errors, and interact with shared logging, topology, and scrubbing helpers.

## Important APIs/data structures
- Print/debug macros: `edac_printk`, `edac_mc_printk`, `edac_mc_chipset_printk`, `edac_dbg`, and related prefixes.
- Conversion helpers `PAGES_TO_MiB` and `MiB_TO_PAGES`.
- `to_mci()` helper for converting from embedded `struct device`.
- Core APIs:
  - `edac_mc_alloc()`
  - `edac_mc_add_mc_with_groups()` / `edac_mc_add_mc()`
  - `edac_mc_free()`
  - `edac_mc_del_mc()`
  - `edac_mc_find()`
  - `find_mci_by_dev()`
  - `edac_mc_find_csrow_by_page()`
  - `edac_raw_mc_handle_error()`
  - `edac_mc_handle_error()`
- Shared globals/exports such as `edac_mem_types[]` and `edac_get_owner()`.

## Control flow
- Drivers allocate `mem_ctl_info` with `edac_mc_alloc()`, then register it with `edac_mc_add_mc()` or `edac_mc_add_mc_with_groups()`.
- Once registered, drivers either provide `mci->edac_check` for polling or report hardware events directly through `edac_mc_handle_error()`.
- Removal is done with `edac_mc_del_mc()` followed by `edac_mc_free()`.
- Error reporting can use either the raw descriptor path or the convenience wrapper that accepts layer positions and message strings directly.

## Dependencies
- Kernel core headers for devices, workqueues, PCI/platform types, RCU, and synchronization.
- `<linux/edac.h>` for `struct mem_ctl_info`, DIMM metadata, and error enums.
- Implementation in `edac_mc.c` and sysfs support in `edac_mc_sysfs.c`.

## Integration points
- This header is the main seam between low-level controller drivers and the shared EDAC MC subsystem.
- The exported error-reporting APIs feed generic logging, trace, sysfs counters, debugfs injection behavior, and optional scrubbing.
- Layer-based topology definitions let drivers describe modern DIMM hierarchies while the core still supports legacy csrow/channel compatibility.

## Risks
- The public API exposes both old and new conceptual models, so driver authors can misuse compatibility fields if they do not understand the layer semantics.
- Error-reporting calls rely on callers providing valid layer indices and sensible grain values; the core sanitizes some cases but cannot infer everything.

## Test/build signals
- Pure header with broad inclusion across EDAC drivers, so compilation success of many drivers is a build-level signal for this contract.
- The declared sysfs-group registration API (`edac_mc_add_mc_with_groups`) indicates explicit support for driver-specific sysfs extensions.
