# Research: sources/linux/arch/mips/bcm63xx/dev-enet.c

## Purpose
Builds BCM63xx Ethernet MAC, shared DMA, and Ethernet-switch platform devices with SoC-specific resources and platform data.

## Important APIs/Data Structures
- Key functions: `bcm63xx_enetdmac_regs_init()`, `register_shared()`, `bcm63xx_enetsw_register()`
- Data structures/types: `struct resource`, `struct platform_device`, `struct bcm63xx_enet_platform_data`, `struct bcm63xx_enetsw_platform_data`
- Exported symbols: `bcm63xx_regs_enetdmac`

## Control Flow
`register_shared()` first publishes the common DMA register regions and chooses the right DMA register layout through `bcm63xx_enetdmac_regs_init()`. Per-port and switch registration functions then fill MMIO/IRQ resources, copy platform data, and call `platform_device_register()`.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/platform_device.h>`, `<linux/export.h>`, `<bcm63xx_dev_enet.h>`, `<bcm63xx_io.h>`, `<bcm63xx_regs.h>`
- Representative call dependencies: `bcm63xx_enetdmac_regs_init()` -> `BCMCPU_IS_6345()`; `register_shared()` -> `bcm63xx_enetdmac_regs_init()`, `bcm63xx_regset_address()`, `BCMCPU_IS_6345()`, `BCMCPU_IS_6328()`, `BCMCPU_IS_6362()`, `BCMCPU_IS_6368()`; `bcm63xx_enetsw_register()` -> `BCMCPU_IS_6328()`, `BCMCPU_IS_6362()`, `BCMCPU_IS_6368()`, `register_shared()`, `bcm63xx_regset_address()`, `bcm63xx_get_irq_number()`

## Integration Points
Called from board registration once MAC addresses, PHY mode, and port topology are known. Exports the DMA register table symbol `bcm63xx_regs_enetdmac` for consumers.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
