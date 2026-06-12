# Research: sources/linux/arch/powerpc/platforms/chrp/pegasos_eth.c

## Purpose
Creates platform devices for the Pegasos II Marvell Ethernet block and tries to enable on-chip SRAM backing for descriptor rings. It is a board-specific workaround layer rather than a generic MAC driver.

## Important APIs/Data Structures
Defines platform resources and `struct mv643xx_eth_platform_data` for the shared block, MDIO block, and Ethernet port 1 device. The key routines are `Enable_SRAM()` and `mv643xx_eth_add_pds()`, which manipulate Marvell registers and register the platform devices.

## Control Flow
`device_initcall(mv643xx_eth_add_pds)` runs during device-init, checks for the Marvell PCI device ID, registers the platform devices, and then attempts to remap registers and configure integrated SRAM windows. If SRAM enabling fails, the code zeroes the SRAM addresses and sizes so the Ethernet driver can continue without that optimization.

## Dependencies
Depends on `mv643xx_eth` platform definitions, platform-device infrastructure, PCI device presence checks, and raw MMIO access to the Marvell bridge block. It is tightly coupled to Pegasos II fixed physical addresses.

## Integration Points
Supplies non-DT platform devices that the generic `mv643xx_eth` and `orion-mdio` drivers bind to. It extends CHRP support only for the Pegasos board family detected elsewhere in the platform setup.

## Risks
The file hardcodes physical addresses and IRQ numbers, so it is only valid for the exact Pegasos II wiring it expects. It also registers devices before attempting SRAM setup, which means consumers must tolerate the post-registration mutation of platform data when SRAM enable fails.

## Test/Build Signals
Build signal is successful linkage with platform-device and `mv643xx_eth` support. Runtime signal is that Pegasos II systems register the Ethernet and MDIO devices, and the MAC operates either with configured SRAM rings or with the fallback zero-SRAM configuration.
