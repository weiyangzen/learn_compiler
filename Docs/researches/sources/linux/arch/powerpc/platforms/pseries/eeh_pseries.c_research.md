# Research: sources/linux/arch/powerpc/platforms/pseries/eeh_pseries.c

## Purpose
This file implements pSeries-specific EEH (Enhanced Error Handling) operations on top of RTAS. It discovers PE configuration addresses, initializes EEH state for PCI devices discovered from the device tree, exposes RTAS-backed reset/state/log/config operations to the generic EEH core, and handles a few SR-IOV-specific recovery cases.

## Important APIs/data structures
The central interface is `struct eeh_ops pseries_eeh_ops`. Important helpers include `pseries_eeh_get_pe_config_addr()`, `pseries_eeh_init_edev()`, `pseries_eeh_get_state()`, `pseries_eeh_reset()`, `pseries_eeh_get_log()`, and `pseries_eeh_configure_bridge()`. RTAS token globals capture service availability such as `ibm_set_eeh_option`, `ibm_set_slot_reset`, and `ibm_configure_pe`. The file works heavily with `struct pci_dn`, `struct eeh_dev`, and `struct eeh_pe`.

## Control flow
During boot, `eeh_pseries_init()` resolves RTAS tokens, validates that mandatory services exist, enables devtree probe mode, installs `ppc_md.pcibios_bus_add_device`, optionally resets PHBs during kdump or reset-devices boots, then hands the ops table to `eeh_init()`. As PCI devices are added, `pseries_pcibios_bus_add_device()` and `pseries_eeh_init_edev()` determine capabilities, find the containing PE config address, enable EEH on a temporary PE handle, insert the device into the PE tree, and save BAR state. Runtime EEH operations translate generic requests into RTAS calls for option changes, state queries, resets, bridge reconfiguration, config-space access, and slot error log retrieval.

## Dependencies
The file depends on RTAS, OF-backed PCI discovery, the generic powerpc EEH core, PCIe capability scanning, optional SR-IOV support, and crash-kernel detection.

## Integration points
It is the machine-dependent backend for the common EEH subsystem, feeding generic PCI error recovery on pSeries. It also integrates with pSeries PCI bus enumeration via `ppc_md.pcibios_bus_add_device` and with SR-IOV allow-unfreeze semantics when available in firmware.

## Risks
Firmware service availability is variable, and the file contains several compatibility fallbacks across token generations. Error recovery correctness depends on accurate PE discovery and on RTAS honoring reset/state semantics. Some recovery flows treat missing support as non-fatal, which can leave devices running without EEH protection. The code is also sensitive to PCI hotplug/rescan timing because devices may be reprobed while recovery is in progress.

## Test/build signals
`machine_arch_initcall(pseries, eeh_pseries_init)` is the activation hook. Successful runtime signals include the boot log line indicating pSeries EEH initialization, devices being inserted into EEH PE trees, RTAS-backed error logs, and functioning recovery after injected or real PCI errors. Kdump boots exercise the PHB reset path.
