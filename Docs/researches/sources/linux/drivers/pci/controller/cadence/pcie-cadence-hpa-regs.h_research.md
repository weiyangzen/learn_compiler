# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-hpa-regs.h

## Purpose
This header defines register offsets and bitfield helpers for Cadence High Performance Architecture PCIe controllers.

## Important APIs and Data Structures
The file provides bank base constants for IP, IP config/control, AXI master common, AXI slave, and AXI master spaces; HPA root-port base and capability offsets; endpoint and root-complex BAR configuration macros; PTM, outbound address translation, inbound BAR translation, PHY layer, debug status, tag-management, bus-number, and EROM offsets. It uses `FIELD_PREP()` and `GENMASK()` heavily to encode register fields.

## Control Flow
There is no executable control flow. The macros are consumed by HPA helpers to compose register values for link detection, detect-quiet timing, outbound memory/IO/config/message windows, inbound BAR targets, and root-port BAR attributes.

## Dependencies
It includes Linux PCI, PCI endpoint, PHY, kernel, and bitfield headers. It is included by `pcie-cadence.h`, making the HPA definitions available to HPA core and host code.

## Integration Points
`pcie-cadence-hpa.c` uses the PHY/debug and outbound translation macros. `pcie-cadence-host-hpa.c` uses the config, PTM, root-port, inbound, and outbound macros. Sky1 supplies bank offsets that combine with these local offsets through `cdns_pcie_hpa_readl()` and `cdns_pcie_hpa_writel()`.

## Risks
Field layout differences from legacy LGA are significant; reusing LGA assumptions would corrupt descriptors. Some macros encode `nbits - 1` while BAR aperture helpers encode `(aperture - 7)`, so callers must pass the expected logarithmic form. Register-bank offset errors in platform data amplify any macro mistake.

## Test and Build Signals
Compile coverage of HPA host/core drivers validates macro names and types. Functional validation is indirect: config cycles, outbound memory/IO, normal messages, inbound DMA, root-port BAR setup, and link-up detection on HPA hardware.
