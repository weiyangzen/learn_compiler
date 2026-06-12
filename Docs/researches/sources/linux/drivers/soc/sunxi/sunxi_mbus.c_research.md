# Research: sources/linux/drivers/soc/sunxi/sunxi_mbus.c

## Purpose
This file applies a DMA direct-mapping offset quirk for older Allwinner MBUS-connected devices that lack an explicit devicetree interconnect description.

## Important APIs/data structures
`sunxi_mbus_devices` lists device compatibles that either sit on the MBUS or allocate DMA buffers on behalf of MBUS hardware, including display engines, CSI, display frontend/backend, and video engines. `sunxi_mbus_platforms` lists SoC compatibles where the notifier should be installed. `sunxi_mbus_nb` is the platform bus notifier.

## Control flow
`sunxi_mbus_init()` runs at `arch_initcall`, checks the machine compatible list, and registers a notifier on `platform_bus_type`. On `BUS_NOTIFY_ADD_DEVICE`, `sunxi_mbus_notifier()` filters devices by OF compatible, skips nodes with an `interconnects` property, then calls `dma_direct_set_offset(dev, PHYS_OFFSET, 0, SZ_4G)`.

## Dependencies
The code depends on OF machine/device matching, platform bus notifications, DMA direct mapping APIs, `PHYS_OFFSET`, and the platform devices being added after notifier registration.

## Integration points
It integrates with legacy Allwinner devicetrees that do not model MBUS interconnects. Display and media drivers benefit indirectly because their DMA allocations get the correct offset.

## Risks
The quirk is compatible-list driven; missing entries leave old devices broken, while overly broad entries can alter DMA behavior unnecessarily. Devices with modern `interconnects` are intentionally skipped, so DT correctness determines whether the old quirk applies.

## Test/build signals
Build with `CONFIG_SUNXI_MBUS`. Runtime validation includes notifier registration on supported SoCs, DMA-capable display/video/camera devices receiving an offset when no `interconnects` property exists, and no offset override for modern interconnect-modeled nodes.
