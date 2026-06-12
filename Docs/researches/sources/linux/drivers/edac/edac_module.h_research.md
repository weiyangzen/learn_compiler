# Research: sources/linux/drivers/edac/edac_module.h

## Purpose
This header centralizes internal EDAC-core declarations shared across EDAC memory-controller, device, PCI, debugfs, and GHES support code. It is not a driver by itself; it defines the internal contract that the EDAC core and individual drivers consume.

## Important APIs/Data Structures
- MC sysfs lifecycle: `edac_mc_sysfs_init/exit`, `edac_create_sysfs_mci_device`, `edac_remove_sysfs_mci_device`.
- EDAC device sysfs lifecycle: `edac_device_register_sysfs_main_kobj`, `edac_device_create_sysfs`, and removers.
- Shared workqueue API: `edac_workqueue_setup`, `edac_queue_work`, `edac_stop_work`, `edac_mod_work`.
- Debugfs API: `edac_debugfs_*` helpers, which either resolve to real functions or compile-time no-op stubs depending on `CONFIG_EDAC_DEBUG`.
- PCI helpers gated by `CONFIG_PCI`: parity check, sysfs setup/teardown, poll interval accessors, and parity event handlers.

## Control Flow
There is no runtime control flow in the header itself. Its main control mechanism is conditional compilation:
- `CONFIG_EDAC_DEBUG` selects between real debugfs helpers and inline stubs.
- `CONFIG_PCI` selects between real EDAC PCI APIs and macro no-ops.
That means downstream code can call these helpers without scattering repeated `#ifdef` logic.

## Dependencies
- Includes `acpi/ghes.h`, `edac_mc.h`, `edac_pci.h`, and `edac_device.h`.
- Assumes EDAC core types such as `mem_ctl_info`, `edac_device_ctl_info`, `dimm_info`, `dentry`, and `delayed_work`.

## Integration Points
- Used by core files like `edac_module.c` and `edac_pci.c`.
- Used by platform and PCI EDAC drivers such as the Freescale, Highbank, GHES, and Intel controllers in this subset.
- Encodes the core build-time feature surface that those drivers rely on.

## Risks
- Stubbed-out macros can hide missing functionality at runtime if callers assume work actually occurred.
- This header couples many EDAC subsystems together; interface drift can break multiple drivers at once.
- Internal-only declarations are broad, so changes here have large rebuild and compatibility impact.

## Test/Build Signals
- Build behavior is strongly shaped by `CONFIG_PCI` and `CONFIG_EDAC_DEBUG`.
- The presence of inline stubs is a signal that some drivers are expected to compile even when optional EDAC features are disabled.
- No direct tests exist here; correctness is inferred from successful compilation and downstream module behavior.
