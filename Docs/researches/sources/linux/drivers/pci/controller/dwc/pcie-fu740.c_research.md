# Research: sources/linux/drivers/pci/controller/dwc/pcie-fu740.c

## Purpose
This file implements the SiFive FU740 DesignWare PCIe Root Complex glue driver. It performs FU740 management-register sequencing, PERST/power GPIO control, auxiliary clock handling, PHY CR parameter programming, and a link-speed workaround for devices that fail to enumerate when initial training starts above Gen1.

## Important APIs/data structures
`struct fu740_pcie` embeds `struct dw_pcie` and stores the management register base, endpoint reset and power-enable GPIOs, `pcie_aux` clock, and controller reset. Key helpers are `fu740_pcie_drive_reset()`, `fu740_phyregwrite()`, `fu740_pcie_init_phy()`, `fu740_pcie_host_init()`, and `fu740_pcie_start_link()`.

## Control flow
Probe allocates state, sets DWC ops and host ops, maps the `mgmt` resource, gets optional reset/power GPIOs, obtains the `pcie_aux` clock and reset line, then calls `dw_pcie_host_init()`. Host init drives endpoint/controller reset, enables the auxiliary clock, holds PHY reset, deasserts power-up reset, writes PHY lane termination/control values for two PHY blocks and four lanes, toggles the auxiliary clock around hold release, and sets RC mode.

Link start temporarily edits the PCIe Link Capabilities supported speed field to 2.5 GT/s under DBI read-only override, enables LTSSM, waits for link, restores the original speed, requests a speed change, and waits again.

## Dependencies
The driver depends on DWC host/link helpers, Linux GPIO descriptors, clocks, reset controls, MMIO polling, PCI capability constants, and platform resources.

## Integration points
It matches `sifive,fu740-pcie`, registers as a built-in platform driver, and integrates with DWC through `dw_pcie_host_ops.init` and `dw_pcie_ops.start_link`. Shutdown asserts reset so firmware or the bootloader sees a clean controller state after reboot.

## Risks
PHY programming uses fixed management-register offsets and hard-coded lane values; a board or SoC variant mismatch can prevent link training. The Gen1-first workaround mutates read-only PCIe capability fields and relies on restoring them even on rare failures. Clock enable/disable around PHY reset must stay ordered.

## Test/build signals
Build signals include `builtin_platform_driver(fu740_pcie_driver)`. Runtime signals include mapped `mgmt` resource, available `pcie_aux` clock/reset, successful PHY ACK polling, link training at Gen1 followed by speed change, and a clean reset assertion on shutdown.
