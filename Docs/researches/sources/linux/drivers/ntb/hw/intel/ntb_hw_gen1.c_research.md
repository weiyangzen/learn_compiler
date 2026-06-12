# Research: sources/linux/drivers/ntb/hw/intel/ntb_hw_gen1.c

## Purpose
`ntb_hw_gen1.c` is both the Intel Gen1 Xeon NTB implementation and the common Intel NTB module entry point. It provides module parameters, PCI probe/remove, shared PCI initialization, common NTB operations, interrupt setup, debugfs dispatch, Gen1 topology and B2B setup, and PCI ID matching for Gen1, Gen3, Gen4, Gen5, and Gen6 devices.

## Important APIs/Data Structures
The file defines common helpers around `struct intel_ntb_dev`: `ndev_mw_to_bar()`, doorbell accessors, scratchpad accessors, MSI-X/MSI/INTx setup through `ndev_init_isr()`, and shared NTB callbacks such as `intel_ntb_mw_count()`, `intel_ntb_peer_mw_get_addr()`, `intel_ntb_link_is_up()`, doorbell callbacks, and scratchpad callbacks.

Gen1-specific static descriptors include `xeon_reg`, `xeon_pri_reg`, `xeon_sec_reg`, `xeon_b2b_reg`, `xeon_pri_xlat`, and `xeon_sec_xlat`. B2B address defaults are exported as `xeon_b2b_usd_addr` and `xeon_b2b_dsd_addr` for use by later generations. `intel_ntb_ops` is the Gen1 `struct ntb_dev_ops`; Gen3 and Gen4 provide their own ops in their files.

## Control Flow
Module initialization creates a debugfs root and registers `intel_ntb_pci_driver`. `intel_ntb_pci_probe()` allocates and initializes `intel_ntb_dev`, dispatches by PCI device ID, initializes PCI resources, calls `xeon_init_dev()`, `gen3_init_dev()`, or `gen4_init_dev()`, resets unsafe flags, polls link state, creates debugfs, and registers with the NTB core.

For Gen1, `xeon_init_dev()` sets errata flags based on PCI ID, reads the PPD register, derives topology through `xeon_ppd_topo()`, detects split BAR mode, calls `xeon_init_ntb()`, and initializes interrupts. `xeon_init_ntb()` configures primary, secondary, or B2B register views, memory-window counts, scratchpads, doorbell masks, and optional B2B memory-window remapping. `xeon_setup_b2b_mw()` programs secondary BAR sizes, base addresses, limits, and outgoing translation offsets.

Interrupt control masks all doorbells, tries MSI-X first, falls back to MSI, then INTx. `ndev_interrupt()` updates heartbeat timestamp, polls link on the link doorbell vector, and reports link and doorbell events to the NTB core. Remove unregisters NTB, removes debugfs, deinitializes ISR and PCI resources, and frees `intel_ntb_dev`.

## Dependencies
This file includes all Intel NTB generation headers because it dispatches to Gen3/Gen4 and exports common helpers. It depends on PCI, MSI/MSI-X, NTB core, debugfs, MMIO, DMA mask, and module parameter APIs. It uses Gen1 register offsets and errata definitions from `ntb_hw_gen1.h` plus common structs and PCI IDs from `ntb_hw_intel.h`.

## Integration Points
The PCI core integrates through `intel_ntb_pci_tbl` and `intel_ntb_pci_driver`. The NTB core integrates through `ntb_register_device()` and `struct ntb_dev_ops`. Gen3 and Gen4 call shared exported functions for memory-window count/address, link status, doorbells, scratchpads, and ISR setup. Debugfs dispatches to Gen1, Gen3, or Gen4 readers based on device ID.

## Risks
This file mixes common module ownership with Gen1 behavior, so changes can affect all Intel generations. Error cleanup uses `xeon_deinit_dev()` for Gen1, Gen3, Gen4, Gen5, and Gen6 paths, which currently delegates to shared ISR teardown but is semantically Gen1-named. B2B setup requires both sides to agree on module parameters and fixed address assumptions. Unsafe errata flags permit operation after warnings if clients call unsafe opt-ins. Memory-window alignment and limit programming are hardware-sensitive and use readback verification to catch failures.

## Test/Build Signals
Build succeeds when the composite `ntb_hw_intel.o` links with Gen3/Gen4 symbols. Runtime signals include `NTB device registered.`, debugfs `info` output, successful MSI-X/MSI/INTx setup logs, and NTB client events for link and doorbell activity. Negative signals include invalid PPD topology, failed B2B memory-window setup, invalid `b2b_mw_idx`, PCI region or MMIO mapping failures, and translation readback returning mismatched values.
