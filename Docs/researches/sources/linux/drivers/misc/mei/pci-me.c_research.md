# Research: sources/linux/drivers/misc/mei/pci-me.c

## Purpose
`pci-me.c` is the primary PCI driver for Intel Management Engine Interface devices across many Intel chipset generations. It binds PCI IDs to MEI hardware configurations, initializes the common MEI core over MMIO, and implements interrupt and power-management policy for ME devices.

## Important APIs/data structures
The large `mei_me_pci_tbl` maps Intel PCI IDs to configuration constants consumed by `mei_me_get_cfg()`. Runtime state is held by `struct mei_device` and hardware-specific `struct mei_me_hw`. Driver lifecycle is exposed through `struct pci_driver mei_me_driver`; PM behavior is described by `mei_me_pm_ops`. `mei_me_read_fws()` reads firmware-status registers from PCI config space and emits trace data.

## Control flow
Probe validates configuration and quirks, enables the PCI function, maps BAR 0, sets 64-bit DMA, allocates the MEI ME device, assigns MMIO and firmware-status read callbacks, registers the MEI core, enables MSI when available, requests a threaded IRQ, starts MEI, configures runtime PM, and replaces native PCI runtime PM with a MEI-specific PM domain when power gating is enabled. Remove and shutdown stop the MEI core, unset the PM domain, disable interrupts, free IRQs, and deregister. System suspend frees IRQ/MSI and stops the device; resume reenables MSI, requests IRQ, restarts MEI, and schedules the timer.

## Dependencies
The file depends on PCI, DMA mapping, IRQ, runtime PM, PM domains, Linux MEI UAPI, and local MEI ME support headers: `mei_dev.h`, `client.h`, `hw-me-regs.h`, `hw-me.h`, and tracing.

## Integration points
It is the canonical provider of MEI devices for the MEI char device and MEI client bus. It calls common MEI lifecycle APIs and shared ME hardware routines. Runtime PM integrates through `mei_me_pg_enter_sync()` and `mei_me_pg_exit_sync()`, while failures schedule `dev->reset_work`.

## Risks
The PCI ID table is broad and configuration-sensitive; wrong `driver_data` can select incompatible register behavior. MSI/shared IRQ selection changes interrupt semantics. PM-domain replacement is necessary to avoid PCI D3 states, but a bad transition can leave the MEI link asleep or require reset. Error paths must avoid leaking registered MEI devices or IRQs.

## Test/build signals
Build signal is `mei_me` compilation with all referenced PCI ID/config constants. Runtime signals include probe on supported Intel ME devices, MSI or shared IRQ operation, HBM client enumeration, runtime D0i3 transitions, system suspend/resume, and successful sysfs/debugfs firmware-status reads.
