# Research: sources/linux/arch/powerpc/sysdev/tsi108_dev.c

## Purpose
Provides common TSI108 device helpers, notably discovery of the CSR base and early registration of `tsi-ethernet` platform devices from device-tree descriptions.

## Important APIs/Data Structures
The exported helpers are `get_csrbase()` and `get_vir_csrbase()`. The main init routine is `tsi108_eth_of_init()`, and it fills a `hw_info` structure for each Ethernet device before attaching that data to the platform device.

## Control Flow
`get_csrbase()` lazily finds the `tsi-bridge` node, translates its first resource, caches the physical CSR base, and returns it; `get_vir_csrbase()` ioremaps that base. At `arch_initcall` time `tsi108_eth_of_init()` iterates `tsi108-ethernet` nodes, translates the register resource, creates a `tsi-ethernet` platform device, extracts the MAC address, resolves `mdio-handle` and `phy-handle`, gathers PHY register base, ID, IRQ, and an optional BCM54xx quirk flag, then attaches that bundle as platform data.

## Dependencies
Depends on OF address/IRQ/network helpers, generic platform-device registration, Ethernet utility helpers, and TSI108-specific types from `asm/tsi108.h`.

## Integration Points
This file bridges TSI108 device-tree descriptions to the older `tsi-ethernet` platform-driver model and exposes bridge CSR base helpers to other TSI108 support code.

## Risks
The code assumes several properties (`mdio-handle`, `phy-handle`, `reg`) exist and does minimal validation before dereferencing them. `get_vir_csrbase()` remaps on each call rather than caching a virtual address, which can lead to repeated mappings if used casually.

## Test/Build Signals
There are no tests. Runtime signals are successful `arch_initcall` registration of `tsi-ethernet` devices and usable CSR-base lookups by companion TSI108 code.
