# Research: sources/linux/drivers/misc/mei/pci-csc.c

## Purpose
`pci-csc.c` is a PCI MEI hardware driver for Intel CSC/discrete graphics platforms. It adapts a CSC PCI device exposing both HECI1 and HECI2 regions to the common MEI core, but selects only the supported HECI2 register window.

## Important APIs/data structures
The main driver object is `struct pci_driver mei_csc_driver`. Probe uses `struct mei_cfg`, `struct mei_device`, and `struct mei_me_hw` from MEI ME hardware support. `mei_csc_read_fws()` overrides firmware-status register reads by using MMIO at `where + 0xC00`. Power management is implemented through `struct dev_pm_ops mei_csc_pm_ops`.

## Control flow
`mei_csc_probe()` gets generation configuration from `mei_me_get_cfg()`, enables the PCI device, maps BAR 0, configures 64-bit coherent DMA, allocates a MEI ME device, points `hw->mem_addr` at `registers + MEI_CSC_HECI2_OFFSET`, registers the MEI device, allocates one interrupt vector, requests a threaded interrupt, starts MEI, and enables runtime PM. `mei_csc_shutdown()` and `mei_csc_remove()` stop MEI, disable interrupts, free IRQ vectors, and deregister. System suspend stops MEI and disables interrupts; resume restarts and schedules the timer. Runtime suspend only succeeds when writes are idle and marks `hw->pg_state = MEI_PG_ON`; runtime resume restores `MEI_PG_OFF` and runs the ME interrupt thread handler to drain queues.

## Dependencies
The file depends on PCI, DMA mapping, threaded IRQs, runtime PM, and MEI ME internals: `client.h`, `hw-me-regs.h`, `hw-me.h`, `mei_dev.h`, and `mei-trace.h`.

## Integration points
The driver matches `PCI_DEVICE_DATA(INTEL, MEI_CRI, MEI_ME_CSC_CFG)`. It reuses generic MEI ME interrupt handlers and core lifecycle calls. `read_fws_need_resume = true` tells shared code that firmware-status reads require the device to be resumed.

## Risks
The hard-coded HECI2 offset and CSC-specific firmware-status offset are platform assumptions. Probe intentionally keeps the character device after `mei_start()` failure to expose status registers, so downstream code must handle a registered but nonfunctional MEI link. Runtime resume manually invokes the IRQ thread handler, which depends on queue state and locking matching MEI ME expectations.

## Test/build signals
Build requires MEI ME hardware support and the CSC PCI ID. Runtime signals include BAR mapping, IRQ allocation, MEI registration, firmware-status sysfs access, successful runtime suspend/resume, and recovery behavior when initial firmware handshake fails.
