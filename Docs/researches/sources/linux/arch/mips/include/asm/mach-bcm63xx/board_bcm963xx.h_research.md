# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/board_bcm963xx.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.

## Important APIs/Data Structures
Key structures: `struct board_info`, `struct bcm63xx_enet_platform_data`, `struct bcm63xx_enetsw_platform_data`, `struct bcm63xx_usbd_platform_data`, `struct gpio_led`.
Representative macros/constants: `BOARD_BCM963XX_H_`, `BCM963XX_CFE_VERSION_OFFSET`, `BCM963XX_NVRAM_OFFSET`.
Direct dependencies pulled in by the header: `linux/types.h`, `linux/gpio.h`, `linux/leds.h`, `bcm63xx_dev_enet.h`, `bcm63xx_dev_usb_usbd.h`.

## Control Flow
Most control flow is indirect: producer code fills the structures or programs the described registers, while consumer code reads fields, iterates arrays, or follows descriptor chains based on the published layout and flag bits.

## Dependencies
Depends on included type headers and, where present, adjacent platform headers that define nested structures or subsystem-specific field types.

## Integration Points
Integration points include early platform discovery, device registration, DMA engine setup, PCI or interrupt routing, and peripheral driver configuration that relies on exact field offsets and bit definitions.
Board registration and platform-device setup consume `struct board_info` to decide which Ethernet, USB, UART, PCI, and LED blocks should be instantiated for a board image.

## Risks
Layout mistakes are high impact because these headers often mirror firmware tables or memory-mapped hardware. Risks include packing mismatches, stale bit definitions, and misuse of flags that only apply to certain board revisions or SoC generations.

## Test/Build Signals
Build signal is successful compilation of code initializing or consuming the structures and macros. Runtime signals include correct board detection, device enumeration, DMA progress, and register programming on target hardware.
