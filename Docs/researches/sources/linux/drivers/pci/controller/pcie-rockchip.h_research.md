# Research: sources/linux/drivers/pci/controller/pcie-rockchip.h

## Purpose
This header is the shared register and data-model definition for Rockchip AXI PCIe host and endpoint drivers. It captures client/core/config/AXI translation registers, bit-field helpers, reset names, and the common controller state.

## Important APIs/Data Structures
`struct rockchip_pcie` stores APB and AXI/MMIO bases, PHY array, resets, clocks, regulators, PERST/reset GPIO, lane/link settings, IRQ domain, message region, RC/EP mode flag, and endpoint memory resource. Register macros cover client configuration, link/debug status, interrupt status/masks, root-port config, AXI outbound/inbound windows, normal messages, endpoint MSI/MSI-X capability registers, endpoint function bases, and BAR/address translation registers.

## Control Flow
The header has no runtime control flow, but its write-mask helper macros (`HWORD_SET_BIT`, `HWORD_CLR_BIT`, `PCIE_CLIENT_CONF_LANE_NUM`) define how `PCIE_CLIENT_CONFIG` is updated safely through the upper 16-bit write mask. Link helper macros (`PCIE_LINK_UP`, `PCIE_LINK_TRAINING_DONE`, `PCIE_LINK_IS_GEN2`, `PCIE_LINK_IS_L2`) encode status interpretation for host and endpoint flows.

## Dependencies
The header depends on Linux clock, hardware bitfield, PCI/ECAM, reset, and kernel bit macros. It also declares helper functions implemented by `pcie-rockchip.c`.

## Integration Points
Both `pcie-rockchip-host.c` and `pcie-rockchip-ep.c` include this header and share the same `struct rockchip_pcie`. The reset-name arrays are consumed by the common DT parser, and the register macros are used throughout ATU, IRQ, link, and BAR programming.

## Risks
The header defines `ROCKCHIP_PCIE_AT_MIN_NUM_BITS`, `ROCKCHIP_PCIE_AT_MAX_NUM_BITS`, and `ROCKCHIP_PCIE_AT_SIZE_ALIGN` twice with matching values; future edits could accidentally diverge. Register offsets are dense and mode-specific, so using an EP macro in RC flow or vice versa can silently program the wrong block. Reset array order is explicitly hardware-sensitive.

## Test/Build Signals
Build failures will appear in all Rockchip PCIe objects if prototypes, register names, or struct fields drift. Runtime validation is indirect through host enumeration, endpoint BAR/MSI behavior, interrupt decoding, lane-map reporting, and suspend/resume use of the shared link-state macros.
