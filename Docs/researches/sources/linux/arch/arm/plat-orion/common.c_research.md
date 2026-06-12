# Research: sources/linux/arch/arm/plat-orion/common.c

## Purpose
This file centralizes common device-registration helpers for Marvell Orion SoCs. It creates and registers platform devices for UARTs, RTC, Ethernet, I2C, SPI, XOR engines, USB EHCI controllers, SATA, and crypto, letting mach-specific init code reuse one implementation instead of duplicating peripheral setup.

## Important APIs/data structures
- Clock helpers:
  - `orion_clkdev_add`
  - `orion_clkdev_init`
- Resource helpers:
  - `fill_resources`
  - `fill_resources_irq`
- Device-specific init entry points:
  - `orion_uart0_init` through `orion_uart3_init`
  - `orion_rtc_init`
  - `orion_ge00_init`, `orion_ge01_init`, `orion_ge10_init`, `orion_ge11_init`
  - `orion_i2c_init`, `orion_i2c_1_init`
  - `orion_spi_init`, `orion_spi_1_init`
  - `orion_xor0_init`, `orion_xor1_init`
  - `orion_ehci_init`, `orion_ehci_1_init`, `orion_ehci_2_init`
  - `orion_sata_init`
  - `orion_crypto_init`
- Static platform-device instances and associated `struct resource` arrays are predeclared and filled in place before registration.

## Control flow
- The common pattern is:
  1. Receive SoC-specific base addresses, IRQs, and platform data from mach code.
  2. Fill `struct resource` entries with MMIO and IRQ ranges.
  3. Attach platform data to the static `struct platform_device`.
  4. Register the device with `platform_device_register` or `platform_device_register_simple`.
- UART setup is factored through `uart_complete`, which also turns a `struct clk` into the serial core's `uartclk`.
- Ethernet setup is factored through `ge_complete`, which registers the shared Ethernet block, optional MDIO device, and the per-port device in the required order.
- Several subsystems pre-populate DMA masks and capability masks before registration, especially XOR and Ethernet.

## Dependencies
- Uses Linux platform-device infrastructure, clock framework, DMA helpers, and many subsystem-specific platform-data structures.
- Depends on `plat/common.h` for declaration consistency.
- Uses resource sizing macros such as `SZ_32`, `SZ_512`, `SZ_16K`.
- Relies on driver names matching subsystem expectations, for example `serial8250`, `rtc-mv`, `orion_spi`, `orion-mdio`, `MV643XX_ETH_NAME`, `MV_XOR_NAME`, and EHCI/SATA/CESA driver names.

## Integration points
- This is the implementation backing the public init declarations in `include/plat/common.h`.
- Mach-specific board or SoC code integrates by calling these `__init` functions with already mapped register bases and IRQ numbers.
- The file bridges platform setup code to generic Linux drivers via platform-device registration and platform data structs.
- `orion_clkdev_init` integrates the same TCLK source with multiple devices unless a newer SoC family overrides it.

## Risks
- The file uses many static `platform_device` instances, so repeated initialization or inconsistent call ordering would be hard to recover from.
- Resource ranges are hand-encoded with offsets; an off-by-one or wrong base address would mis-register MMIO windows and fail only at runtime.
- Correctness depends on driver-name conventions and platform-data ABI matching the target subsystem drivers.
- Clock enable/rate retrieval for UARTs happens during init and assumes the provided `struct clk *` is valid and usable that early.

## Test/build signals
- Build signals come from successful compilation against platform-data headers and driver name constants.
- Runtime validation should cover one instance from each family:
  - UART console registration
  - Ethernet/MDIO probing
  - I2C and SPI controller visibility
  - timer-independent peripheral DMA paths like XOR
- The repeated helper structure makes targeted smoke tests valuable, because one helper bug can fan out across several peripherals.
