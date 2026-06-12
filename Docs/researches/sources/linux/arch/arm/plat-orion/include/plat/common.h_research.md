# Research: sources/linux/arch/arm/plat-orion/include/plat/common.h

## Purpose
This header is the public declaration surface for Orion platform-common initialization helpers. It lets mach-specific code call shared peripheral-registration routines without depending on the implementation details in `common.c`.

## Important APIs/data structures
- Declares the full peripheral init API set:
  - UARTs: `orion_uart0_init` through `orion_uart3_init`
  - RTC: `orion_rtc_init`
  - Ethernet: `orion_ge00_init`, `orion_ge01_init`, `orion_ge10_init`, `orion_ge11_init`
  - I2C: `orion_i2c_init`, `orion_i2c_1_init`
  - SPI: `orion_spi_init`, `orion_spi_1_init`
  - XOR: `orion_xor0_init`, `orion_xor1_init`
  - USB EHCI: `orion_ehci_init`, `orion_ehci_1_init`, `orion_ehci_2_init`
  - SATA: `orion_sata_init`
  - Crypto: `orion_crypto_init`
  - clock registration: `orion_clkdev_add`, `orion_clkdev_init`
- References subsystem-specific platform-data types such as `struct mv643xx_eth_platform_data`, `struct mv_sata_platform_data`, and `enum orion_ehci_phy_ver`.

## Control flow
- This header itself has no executable flow, but it organizes platform init around a call-based pattern:
  1. mach code computes MMIO base addresses, IRQ numbers, and platform data
  2. mach code invokes one of these `__init` helpers
  3. `common.c` fills resources and registers a platform device
- The presence of multiple narrowly scoped init functions shows that the intended control model is explicit per-peripheral setup, not a single monolithic platform bootstrap call.

## Dependencies
- Includes `<linux/mv643xx_eth.h>` and `<linux/platform_data/usb-ehci-orion.h>` to make some public signatures complete.
- Forward-declares `struct mv_sata_platform_data` to avoid extra include cost.
- Depends on `struct clk`, `resource_size_t`, and `void __iomem *` being visible from normal kernel include chains.

## Integration points
- `common.c` is the implementing file for every declaration here.
- The header is the main cross-file bridge from mach-specific init code to Orion shared platform setup.
- It also defines the expected platform-data contract between the Orion platform layer and subsystem drivers registered by `common.c`.

## Risks
- Because this is a broad umbrella header, signature drift between declaration and implementation would affect many subsystems at once.
- The API exposes raw base addresses and IRQ numbers; there is little type safety against passing the wrong resource tuple to the wrong helper.
- Forward declarations reduce include weight but make it easier for call sites to compile without seeing the full semantics of the platform-data structures they are populating.

## Test/build signals
- The immediate signal is successful compilation of `common.c` and any callers that include this header.
- Interface coverage should ensure each declared function is implemented and used with matching parameter types.
- Runtime smoke tests should exercise at least one representative peripheral from each family because this header fans out into many independent registration paths.
