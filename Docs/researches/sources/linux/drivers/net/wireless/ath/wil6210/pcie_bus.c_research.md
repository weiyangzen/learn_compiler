# Research: sources/linux/drivers/net/wireless/ath/wil6210/pcie_bus.c

## Purpose

`pcie_bus.c` is the PCI bus driver for wil6210 hardware. It handles module parameters for MSI and factory-test mode, device capability discovery, PCI resource setup, DMA mask selection, platform integration, probe/remove, PM callbacks, and module registration.

## Important APIs and Data Structures

- Module parameters `n_msi` and `ftm_mode` control interrupt allocation style and factory-test mode.
- `wil_set_capabilities()` detects hardware capabilities and configures driver fields such as hardware version, EDMA support, firmware names, and platform capability bits.
- `wil_disable_irq()` and `wil_enable_irq()` wrap IRQ disable/enable for the active PCI IRQ layout.
- `wil_if_pcie_enable()` and `wil_if_pcie_disable()` handle PCI bus mastering, IRQ vector allocation, IRQ init/fini, and device enable/disable sequencing.
- `wil_pcie_probe()` performs allocation, platform init, PCI enable, BAR mapping, capability setup, DMA mask selection, interface registration, optional WMI-only firmware load, debugfs setup, and runtime PM enablement.
- `wil_pcie_remove()` reverses probe and removes VIFs, netdev/wiphy objects, debugfs, PCI mappings, and platform state.
- `wil6210_suspend()`/`wil6210_resume()` and PM wrappers connect PCI PM to wil6210 suspend/resume logic.
- `wil6210_driver` and `wil6210_pcie_ids` register the PCI driver and supported device IDs.

## Control Flow

Module init initializes the platform layer and registers the PCI driver. Probe validates BAR size, allocates wil state, initializes platform callbacks, enables PCI, maps BAR0, discovers hardware capability, chooses the strongest usable DMA mask, clears IRQs, enables the PCI interface, registers netdev/wiphy, optionally loads WMI-only firmware, registers PM notifier, creates debugfs, and allows runtime PM. Remove disables runtime PM, removes debugfs and VIFs under appropriate locks, unregisters the interface, disables PCI, unmaps resources, and frees private state. Suspend checks whether radio should stay on, validates suspend eligibility, calls core suspend, and toggles PCI bus mastering when the radio is off; resume mirrors that flow.

## Dependencies

The file depends on Linux PCI, DMA mask, MSI/MSI-X or INTx IRQ APIs, PM notifier/runtime PM APIs, wil6210 core allocation and reset functions, platform abstraction callbacks, debugfs lifecycle, P2P cleanup, and netdevice/wiphy registration.

## Integration Points

This is the top-level integration point for the driver module. It calls into `netdev.c` for interface allocation/registration, `interrupt.c` for IRQ init/fini, `main.c` for reset and lifecycle, `pm.c` for suspend/resume policy, and `debugfs.c` for diagnostics. Platform callbacks can request ramdump and firmware recovery through the registered ROPs.

## Risks

Probe has many rollback labels; each new resource must be unwound in the correct order. DMA mask fallback differs between legacy DMA and EDMA, so changing capability detection can break DMA addressing. Runtime PM, system PM, and active VIF state interact with PCI bus mastering and platform control. WMI-only firmware load errors are intentionally ignored for debugging, which can leave a partially usable diagnostic state.

## Test and Build Signals

Build signals include PCI driver registration and PM op macros. Runtime signals include successful probe for listed PCI IDs, correct IRQ mode for `n_msi` values, valid DMA mask selection, debugfs creation, clean remove/unload, suspend/resume with and without active interfaces, runtime suspend/resume, and platform ramdump/recovery callback behavior.
