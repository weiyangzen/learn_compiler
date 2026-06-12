# Research: sources/linux/drivers/edac/edac_mc_sysfs.c

## Purpose
This file implements sysfs and device-model exposure for EDAC memory controllers and their DIMMs/ranks. It also owns the module parameters for global MC logging/panic/polling policy and binds MC registration to optional debugfs support.

## Important APIs/data structures
- Global policy variables and getters:
  - `edac_mc_log_ue`
  - `edac_mc_log_ce`
  - `edac_mc_panic_on_ue`
  - `edac_mc_poll_msec`
- `edac_set_poll_msec()`: module-parameter setter that validates the poll interval and notifies the MC workqueue code.
- DIMM device attributes: location, label, size, memory type, device width, EDAC mode, CE count, and UE count.
- MC device attributes: counter reset, controller name, size, time since reset, no-info counts, total counts, max location, and conditionally visible scrub rate.
- `edac_create_sysfs_mci_device()` / `edac_remove_sysfs_mci_device()`: public constructors/destructors for MC sysfs and DIMM child devices.
- `edac_mc_sysfs_init()` / `edac_mc_sysfs_exit()`: creation and removal of the parent `"mc"` device node on the EDAC bus.

## Control flow
- Module parameters are registered at file scope; reads use simple getters and writes to `edac_mc_poll_msec` invoke `edac_mc_reset_delay_period()`.
- When an `mci` is added, `edac_create_sysfs_mci_device()` attaches the MC device under the parent `"mc"` device, applies any driver-specific groups, and creates child devices for each populated DIMM/rank.
- `edac_create_dimm_object()` names child devices as `dimmN` or `rankN` depending on `mci->csbased`.
- MC attributes expose counters and topology summaries; `reset_counters` clears controller, csrow/channel, and DIMM counters and resets the elapsed-time baseline.
- `mci_attr_is_visible()` makes the scrub-rate file readable and/or writable only when the low-level driver provided the corresponding callbacks.
- On removal, DIMM devices are unregistered first, debugfs is removed in debug builds, and finally the MC device is deleted.

## Dependencies
- EDAC MC core APIs, especially DIMM iteration helpers and poll-reset callback.
- Generic kernel device/sysfs infrastructure.
- Debugfs integration via `edac_create_debugfs_nodes()` and `edac_debugfs_remove_recursive()`.

## Integration points
- This file is the bridge between `mem_ctl_info` objects created in `edac_mc.c` and the userspace-visible EDAC sysfs hierarchy.
- Low-level drivers can augment the default MC sysfs by passing extra attribute groups into `edac_mc_add_mc_with_groups()`.
- Debugfs fake injection becomes available per MC because `edac_create_sysfs_mci_device()` also calls the debugfs setup helper.

## Risks
- Poll interval enforcement requires values of at least 1000 ms, so drivers/users expecting finer-grained polling cannot get it through the generic parameter.
- The DIMM label store path does minimal sanitization beyond size and newline trimming.
- The sysfs representation intentionally hides unpopulated DIMMs, which is convenient operationally but can obscure total slot topology to tools that only scan child devices.

## Test/build signals
- Module parameters are a direct build/runtime interface signal for this file.
- Runtime validation includes presence of `/sys/.../mc/mcN` nodes, populated child `dimmN`/`rankN` devices, visible scrub-rate file when supported, and working counter reset behavior.
