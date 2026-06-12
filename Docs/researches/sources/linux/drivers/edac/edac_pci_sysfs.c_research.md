# Research: sources/linux/drivers/edac/edac_pci_sysfs.c

## Purpose
This file provides the sysfs and policy layer for EDAC PCI parity handling. It exposes global knobs under the EDAC sysfs tree, creates per-controller PCI instance kobjects, maintains parity counters, scans PCI devices for parity status, and turns driver-reported parity/non-parity events into logged and optionally fatal system actions.

## Important APIs/Data Structures
- Policy variables: `check_pci_errors`, `edac_pci_panic_on_pe`, `edac_pci_log_pe`, `edac_pci_log_npe`, `edac_pci_poll_msec`.
- Global counters: `pci_parity_count`, `pci_nonparity_count`.
- Kobject infrastructure:
  - `instance_attribute` for per-controller files like `pe_count` and `npe_count`.
  - `edac_pci_dev_attribute` for global EDAC PCI sysfs attributes.
- Exported helpers: `edac_pci_create_sysfs()`, `edac_pci_remove_sysfs()`, `edac_pci_do_parity_check()`, `edac_pci_clear_parity_errors()`, `edac_pci_handle_pe()`, and `edac_pci_handle_npe()`.

## Control Flow
Sysfs setup starts with `edac_pci_main_kobj_setup()`, which creates `/sys/devices/system/edac/pci` once and reference-counts it. Each registered controller then gets an instance kobject such as `pci0` plus a symlink to its underlying device. Runtime parity scanning uses `for_each_pci_dev()` and `edac_pci_dev_parity_test()` to read and clear PCI status/secondary status bits, increment counters, and log parity or system errors. Driver callbacks like `edac_pci_handle_pe()` increment per-controller counts, log messages if enabled, and trigger a full parity scan; if parity count increases and `edac_pci_panic_on_pe` is set, the system panics.

## Dependencies
- Linux module, sysfs, kobject, PCI config-space access, and EDAC core logging.
- `edac_pci.h` for controller structures.
- `edac_module.h` for access to the EDAC sysfs subsystem root.

## Integration Points
- Called by `edac_pci.c` during controller add/remove.
- Serves generic PCI parity support used by controller drivers that instantiate `edac_pci_ctl_info`.
- Shares policy with the EDAC core through module parameters and exported getters.

## Risks
- PCI scan logic operates globally across all PCI devices, so false positives or broken parity status bits on one device affect subsystem-wide reporting.
- Kobject reference counting is nontrivial: main and instance lifetimes are nested and tied to module references.
- The code clears status bits by writing back what it read, so ordering mistakes could hide transient hardware state.

## Test/Build Signals
- Module parameters directly expose runtime behavior for manual validation.
- Exported symbols and sysfs files are the primary integration signal.
- `CONFIG_PCI` is assumed; there are no in-file unit tests, so validation is operational: sysfs tree creation, counter updates, and parity logs/panic behavior.
