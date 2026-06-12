# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_pci.h

## Purpose
This header defines the central t7xx PCI device context, PCIe register base bookkeeping, modem mode enum, PM entity interface, and public PCI/PM helper APIs.

## Important APIs/data structures
`struct t7xx_addr_base` stores mapped and translated register bases. `enum t7xx_mode` describes user-visible device mode. `struct t7xx_pci_dev` aggregates interrupt callbacks, PCI device pointer, base addresses, modem/netdev pointers, RGU state, completions, PM entity list/locks, sleep lock counters, debugfs state, mode, and debug-port visibility. `struct md_pm_entity` defines suspend/resume callback hooks for CLDMA/DPMAIF-like internal modules.

## Control flow
Subsystems populate interrupt callback arrays and register PM entities through this API. Data-path code disables/enables PCIe sleep around hardware access, and reset/reprobe helpers are used by modem ops and sysfs mode changes.

## Dependencies
It includes Linux PCI, completion, IRQ, mutex, spinlock, and type headers plus register constants.

## Integration points
Every t7xx subsystem receives or reaches `struct t7xx_pci_dev`. MHCCIF uses base addresses and completions; PCIe MAC uses the register base; modem ops store `md`; netdev stores `ccmni_ctlb`; PM entities are registered by lower-level engines.

## Risks
This is a high-blast-radius header. Layout changes can affect all subsystems. PM callback ordering and IDs must be unique; duplicate entity registration returns `-EEXIST`. Mode values must stay aligned with sysfs string arrays in `t7xx_pci.c`.

## Test/build signals
Compilation of the full t7xx driver validates consumers. Runtime signals include balanced sleep lock use, mode sysfs notifications, PM entity registration/unregistration, and correct reset/reprobe behavior.
