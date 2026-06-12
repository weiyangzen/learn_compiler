# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_pci.c

## Purpose
This file is the PCI driver for the MediaTek t7xx WWAN modem. It handles PCI probe/remove, BAR mapping, DMA masks, MSI-X setup, sysfs controls, runtime/system PM, PCIe sleep locking, reset/reprobe flows, and top-level initialization of MHCCIF and modem subsystems.

## Important APIs/data structures
Public functions include `t7xx_mode_update`, `t7xx_pci_pm_init_late`, `t7xx_pci_pm_exp_detected`, `t7xx_pci_pm_entity_register`, `t7xx_pci_pm_entity_unregister`, `t7xx_pci_disable_sleep`, `t7xx_pci_enable_sleep`, `t7xx_pci_sleep_disable_complete`, `t7xx_pci_reprobe_early`, and `t7xx_pci_reprobe`. The driver exposes sysfs attributes `t7xx_mode` and `t7xx_debug_ports`, and registers a `pci_driver` with PM operations and device IDs.

## Control flow
Probe allocates `t7xx_pci_dev`, enables the device, maps IREG/EREG BARs, sets DMA masks, initializes PM state, programs PCIe ATR, calculates register bases, initializes MHCCIF, initializes modem subsystems, installs sysfs attributes, requests MSI-X interrupts, and enables MHCCIF/PCIe interrupts. PM suspend disables low-power paths, calls registered PM entity suspend hooks, sends MD/AP suspend requests over MHCCIF, then calls late hooks. Resume handles possible reboot/exception states, reinitializes PCIe/MHCCIF when needed, sends resume requests, calls resume hooks, and restores interrupt state.

## Dependencies
It depends on PCI, runtime PM, DMA, completions, locking, module APIs, MHCCIF, modem ops, PCIe MAC, register definitions, FSM, and port proxy debug controls.

## Integration points
This file owns `struct t7xx_pci_dev`, the central object used by MHCCIF, modem, CLDMA, DPMAIF, port proxy, and netdev code. Internal hardware modules register PM entities here, and interrupt callback arrays are populated by subsystem init functions before `request_threaded_irq`.

## Risks
PM and reset paths are stateful and timing-sensitive; incorrect state checks can suspend during init, lose an exception, or fail to reprobe after D3/L3 resume. `t7xx_pci_enable_sleep` decrements a shared counter, so callers must balance disable/enable. Sysfs-triggered reset/fastboot paths interact with runtime PM and FSM stop/start sequencing.

## Test/build signals
Signals include successful PCI probe on listed IDs, sysfs mode transitions, MSI-X request success, runtime suspend/resume, system sleep/wake, PM entity callbacks, debug port toggling, and clean remove without IRQ or PM reference leaks.
