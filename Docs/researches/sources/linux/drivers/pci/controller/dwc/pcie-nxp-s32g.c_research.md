# Research: sources/linux/drivers/pci/controller/dwc/pcie-nxp-s32g.c

## Purpose
This file implements the NXP S32G DesignWare PCIe host controller driver. It handles S32G controller registers, Root Port mode selection, LTSSM enable/disable, SerDes PHY initialization from Root Port child nodes, runtime PM, message-based ATU use, and an ACE/coherency workaround for traffic targeting peripheral space.

## Important APIs/data structures
`struct s32g_pcie` embeds `struct dw_pcie`, stores controller MMIO, and owns a list of `struct s32g_pcie_port` entries, each holding a PHY. Important APIs are `s32g_pcie_start_link()`, `s32g_pcie_stop_link()`, `s32g_init_pcie_controller()`, `s32g_pcie_reset_mstr_ace()`, `s32g_init_pcie_phy()`, and `s32g_pcie_parse_ports()`.

## Control flow
Probe allocates state, maps the `ctrl` resource, parses available child nodes of type `pci` for PHYs and optional `num-lanes`, enables runtime PM, disables LTSSM, initializes and powers all SerDes PHYs in PCIe mode, assigns host ops, enables ATU messages, and calls `dw_pcie_host_init()`. Host init programs Root Port device type, clears SRIS mode, resets DWC coherency settings, sets the memory/peripheral boundary in coherency registers, enables SRIS deskew behavior, and enables Gen3 equalization phases.

Suspend/resume delegate to DWC noirq helpers. Deinit disables LTSSM and powers down/exits parsed PHYs.

## Dependencies
The driver depends on DWC host APIs, Linux PHY framework, runtime PM, OF child-node parsing, platform MMIO resources, bitfield helpers, and PCI register definitions from `pcie-designware.h`.

## Integration points
It matches `nxp,s32g2-pcie`, registers as a built-in asynchronous platform driver, and sets `pp->use_atu_msg = true` so DWC host code can use message ATU support. Root Port child nodes supply PHYs and lane count.

## Risks
The coherency boundary is hard-coded to `0x80000000` as the start of DDR from Linux's perspective. If the memory map differs, coherent PCIe traffic such as MSIs can still be misrouted or dropped. Error cleanup removes port list entries, so later code must not assume parsed ports remain after failed PHY init.

## Test/build signals
Build signals include `builtin_platform_driver(s32g_pcie_driver)` and OF module table. Runtime signals include PHY mode/power success, DWC host init success, LTSSM enable on link start, no ACE-related MSI loss, and suspend/resume through DWC helpers.
