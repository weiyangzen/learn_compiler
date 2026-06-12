# Research: sources/linux/arch/mips/bcm63xx/dev-usb-usbd.c

## Purpose
Registers the BCM63xx USB device-controller block as a platform device.

## Important APIs/Data Structures
- Key functions: `bcm63xx_usbd_register()`
- Data structures/types: `struct resource`, `struct platform_device`, `struct bcm63xx_usbd_platform_data`
- Notable macros/constants: `NUM_MMIO`, `NUM_IRQ`

## Control Flow
`bcm63xx_usbd_register()` fills resource descriptors and platform data, then registers the device when the board requests USB device mode.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/platform_device.h>`, `<linux/dma-mapping.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_dev_usb_usbd.h>`
- Representative call dependencies: `bcm63xx_usbd_register()` -> `BCMCPU_IS_6328()`, `BCMCPU_IS_6368()`, `bcm63xx_regset_address()`, `bcm63xx_get_irq_number()`, `platform_device_add_data()`, `platform_device_register()`

## Integration Points
Hooks BCM63xx board policy into the USB gadget driver layer.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
