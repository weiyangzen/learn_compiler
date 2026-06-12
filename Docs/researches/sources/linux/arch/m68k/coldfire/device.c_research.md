# Research: sources/linux/arch/m68k/coldfire/device.c

## Purpose
This file registers the generic on-SoC platform devices common across many ColdFire families. It covers UARTs, one or two FEC Ethernet blocks, QSPI, up to six I2C controllers, eDMA, eSDHC, and FlexCAN, plus QSPI chip-select GPIO handling.

## Important APIs/Data Structures
- `mcf_uart_platform_data[]` and `mcf_uart`: describe a variable-length set of UART instances.
- `mcf_fec0` / `mcf_fec1`: platform devices for FEC or `enet-fec`, depending on `CONFIG_M5441x`.
- `mcf_qspi_data` and `mcf_cs_control`: QSPI bus metadata plus board-independent chip-select callbacks.
- `mcf_i2c{0..5}`: optional `imx1-i2c` platform devices.
- `mcf_edma_data` and `mcf_edma_map[]`: eDMA platform metadata and slave-channel mappings.
- `mcf_esdhc` and `mcf_flexcan0`: optional storage and CAN devices.
- `mcf_devices[]`: master platform-device array registered at `arch_initcall()` time.
- `mcf_uart_set_irq()`: writes autovector/interrupt-vector configuration into UART hardware on parts that support `MCFUART_UIVR`.

## Control Flow
The file is mostly declarative. Static resources and platform data are compiled in under feature macros. During boot, `mcf_init_devices()` first calls `mcf_uart_set_irq()` for affected parts, then passes `mcf_devices` to `platform_add_devices()`. If QSPI support is enabled, the runtime SPI driver can call `mcf_cs_setup()`/`mcf_cs_select()`/`mcf_cs_deselect()` to manage GPIO-backed chip selects.

## Dependencies
Dependencies include many ColdFire address and IRQ macros, generic platform-bus registration, GPIO APIs, FEC platform data, eDMA and eSDHC platform-data headers, and optional FlexCAN support. The concrete device set varies heavily with preprocessor symbols.

## Integration Points
This file is the bridge from low-level BSP pin/clock setup into the Linux platform bus. Drivers such as `mcfuart`, `fec`/`enet-fec`, `mcfqspi`, `imx1-i2c`, `mcf-edma`, `sdhci-esdhc-mcf`, and `flexcan-mcf5441x` all rely on the resources described here.

## Risks
Because the resource tables are compile-time selected, mismatched address or IRQ macros in architecture headers can silently mis-register devices. QSPI chip-select setup assumes specific GPIO ownership and may conflict with board files that repurpose the same pins. `platform_add_devices()` return handling is ignored, so partial registration failures would only surface through missing child devices later.

## Test/Build Signals
- Built with common ColdFire support and activated via `arch_initcall(mcf_init_devices)`.
- Runtime signals are platform devices appearing for the enabled peripherals and UART interrupts working with the configured vectors.
- There are no dedicated tests; practical validation is successful probing of the registered child drivers.
