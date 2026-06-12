# Research: sources/linux/drivers/bus/fsl-mc/dprc-driver.c
## Purpose
This file is the active Linux driver for DPRC objects, the fsl-mc containers that own other Management Complex objects. It discovers and synchronizes child MC objects into Linux devices, initializes per-container resource pools and IRQ pools, configures container interrupts, and reacts to hotplug-style MC events by rescanning the container.

## Important APIs/Data Structures
`struct fsl_mc_child_objs` temporarily packages an array of MC object descriptors for child-removal scans. The file heavily manipulates `struct fsl_mc_device`, `struct fsl_mc_bus`, `struct fsl_mc_obj_desc`, and the bus resource/IRQ infrastructure defined elsewhere in the subsystem.

Important exported or externally relevant functions are `dprc_remove_devices()`, `fsl_mc_device_lookup()`, `dprc_scan_container()`, `disable_dprc_irq()`, `get_dprc_irq_state()`, `enable_dprc_irq()`, `dprc_setup()`, and `dprc_cleanup()`. Internal orchestration lives in `dprc_scan_objects()`, `dprc_add_new_devices()`, `dprc_irq0_handler_thread()`, `dprc_setup_irq()`, `dprc_probe()`, and `dprc_remove()`.

## Control Flow
When a DPRC device binds, `dprc_probe()` calls `dprc_setup()` to open the container, create or reuse an MC I/O portal, attach an MSI domain if available, query attributes and API version, and set up optional UAPI access for the root DPRC. It then calls `dprc_scan_container()`, which initializes all resource pools and serializes `dprc_scan_objects()` under `scan_mutex`.

`dprc_scan_objects()` asks MC firmware for the current object count and per-object descriptors, accumulates IRQ requirements, optionally pre-populates the IRQ pool, removes Linux child devices that are no longer present, and adds new ones. It intentionally adds allocatable objects (`dpbp`, `dpcon`, `dpmcp`) before non-allocatable functional objects so consumer drivers can allocate resources during their own probe callbacks.

After the initial scan, `dprc_setup_irq()` allocates a DPRC interrupt, disables and clears it, registers `dprc_irq0_handler_thread()`, and then enables all causes. When the MC later reports object-added, object-removed, object-created, object-destroyed, or container-destroyed events, the threaded IRQ handler clears status and rescans the container.

Unbind flows reverse the process: `dprc_remove()` tears down container IRQ handling, removes all Linux child devices, and calls `dprc_cleanup()` to destroy IRQ pools, close the DPRC handle, destroy child DPRC MC portals, or remove the root UAPI device file.

## Dependencies
The file depends on the broader fsl-mc subsystem: MC command wrappers from `dprc.c`, resource/IRQ helpers from `fsl-mc-allocator.c` and MSI support, generic device-model helpers, and the private type/command definitions in `fsl-mc-private.h`. It also depends on an MSI domain when interrupt support is available.

## Integration Points
This file binds to objects of type `"dprc"` via the `fsl_mc_driver` match table and is the subsystem's bridge between MC firmware topology and Linux device-model topology. It also integrates with the optional userspace MC device file for the root DPRC and with other function drivers by ensuring allocatable child objects are probed first.

## Risks
This is a synchronization-heavy orchestration file. It coordinates firmware state, device-model add/remove ordering, IRQ-pool sizing, allocatable-resource population, and hotplug rescans under a mutex. Bugs here can leak devices, remove devices still in use, mis-size IRQ pools, or race rescans against teardown.

It also treats transient `dprc_get_obj()` failures by marking entries invalid and continuing, which keeps the scan alive but can leave Linux temporarily out of sync with MC topology. Version/API assumptions during `dprc_setup()` and the split behavior between root and child DPRCs add further complexity.

## Test/Build Signals
Build signals include successful registration of the `fsl_mc_dprc` driver and linkage with the rest of the subsystem. Runtime signals include container-scan logs, IRQ configuration success, creation/removal of child MC devices under a DPRC, and proper reaction to MC object-change interrupts. Failures often surface as `dprc_get_obj_count()`, `dprc_scan_objects()`, or IRQ setup errors during probe or hotplug events.
