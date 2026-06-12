# Research: sources/linux/drivers/ssb/driver_gige.c

## Purpose
This file implements the SSB Broadcom Gigabit Ethernet core bridge. It exposes the Ethernet core as a single-device PCI bus, fixes resources and IRQs, and registers an SSB driver for the GigE core.

## Important APIs/Data Structures
`ssb_gige_tbl` matches `SSB_DEV_ETHERNET_GBIT`. `struct ssb_gige` instances hold the SSB device, lock, PCI ops, PCI controller, and resource descriptors. Important functions include `ssb_gige_probe()`, `pdev_is_ssb_gige_core()`, `ssb_gige_pcibios_plat_dev_init()`, `ssb_gige_map_irq()`, and `ssb_gige_init()`.

## Control Flow
Probe allocates the bridge state, initializes PCI config read/write ops, enables the SSB core, maps BAR0 from `SSB_ADMATCH1`, enables PCI memory space, configures write flushing, adjusts RGMII/GMII bypass bits, stores driver data, and registers a PCI controller. PCI config access only supports slot 0 function 0 and serializes register reads/writes with a spinlock.

## Dependencies
The file depends on SSB core accessors, SSB GigE register definitions, Linux PCI core APIs, resource management, and MIPS IRQ mapping via `ssb_mips_irq()`. It is compiled when `CONFIG_SSB_DRIVER_GIGE` is selected.

## Integration Points
`main.c` registers the SSB driver through `ssb_gige_init()`. `embedded.c` searches registered SSB buses to fix platform PCI devices and map IRQs for devices behind the GigE bridge. Ethernet drivers can identify these PCI devices through `pdev_is_ssb_gige_core()`.

## Risks
The emulated PCI bus supports only one device/function, so unexpected topology is rejected. Resource and IRQ fixups assume MIPS embedded interrupt numbering. Write flushing has documented limitations from IRQ context, making driver-level manual flushes important. Incorrect RGMII detection can misconfigure PHY bypass behavior.

## Test/Build Signals
Build with `CONFIG_SSB_DRIVER_GIGE`, `CONFIG_SSB_EMBEDDED`, and MIPS PCI support. Runtime validation should include SSB GigE core probe, PCI controller registration, BAR0 resource fixup, IRQ line assignment, RGMII/GMII mode detection, and config-space reads/writes for the generated PCI device.
