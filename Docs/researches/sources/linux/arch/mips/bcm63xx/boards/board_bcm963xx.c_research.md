# Research: sources/linux/arch/mips/bcm63xx/boards/board_bcm963xx.c

## Purpose
Defines the BCM963xx board database and performs board-specific registration of peripherals, LEDs, fallback SPROM data, and topology quirks.

## Important APIs/Data Structures
- Key functions: `bcm63xx_get_fallback_sprom()`, `board_prom_init()`, `board_setup()`, `board_register_devices()`
- Data structures/types: `struct board_info`, `struct ssb_sprom`, `struct ssb_bus`, `struct bcm_hcs`, `struct gpio_led_platform_data`, `struct platform_device`
- Notable macros/constants: `pr_fmt`, `HCS_OFFSET_128K`

## Control Flow
`board_prom_init()` derives the board name from chip-select flash contents, boot tags, or NVRAM and matches it against the static board table. `board_setup()` validates CPU compatibility and applies early quirks. `board_register_devices()` then conditionally registers UART, PCMCIA, Ethernet, switch, USB device, SPI, HSSPI, flash, LEDs, and optional reset GPIO handling based on the selected `board_info` entry.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/platform_device.h>`, `<linux/ssb/ssb.h>`, `<asm/addrspace.h>`, `<bcm63xx_board.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_dev_uart.h>`, `<bcm63xx_regs.h>`, `<bcm63xx_io.h>`, `<bcm63xx_nvram.h>`
- Representative call dependencies: `bcm63xx_get_fallback_sprom()` -> `memcpy()`, `pr_err()`; `board_prom_init()` -> `select()`, `BCMCPU_IS_6328()`, `BCMCPU_IS_6362()`, `bcm_mpi_readl()`, `MPI_CSBASE_REG()`, `KSEG1ADDR()`; `board_setup()` -> `panic()`, `pr_info()`, `bcm63xx_get_cpu_id()`; `board_register_devices()` -> `bcm63xx_uart_register()`, `bcm63xx_pcmcia_register()`, `bcm63xx_nvram_get_mac_address()`, `bcm63xx_enet_register()`, `bcm63xx_enetsw_register()`, `bcm63xx_usbd_register()`

## Integration Points
Acts as the policy layer above BCM63xx device helper files such as `dev-enet.c`, `dev-spi.c`, `dev-uart.c`, and `dev-flash.c`.

## Risks
- Unsupported hardware IDs or malformed boot state can hard-stop boot because this file uses `panic()` in some failure paths.
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
