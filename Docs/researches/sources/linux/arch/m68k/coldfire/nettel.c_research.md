# Research: sources/linux/arch/m68k/coldfire/nettel.c

## Purpose
This file provides NETtel board-specific startup support for two SMC9196 Ethernet devices. It reassigns one device's address decode, adjusts chip-select timing, enables autovector interrupts, programs MAC addresses from flash, and registers both devices on the platform bus.

## Important APIs/Data Structures
- `nettel_smc91x_{0,1}_resources[]`: memory and IRQ resources for the two Ethernet ports.
- `nettel_smc91x[]` and `nettel_devices[]`: platform devices exposed as `"smc91x"`.
- `nettel_macdefault[]`: fallback MAC address if flash contents are all `0xffff`.
- `nettel_smc91x_setmac()`: writes MAC address words directly into the SMC9196 register bank.
- `nettel_smc91x_init()`: performs the critical remap, timing, autovector, and MAC-programming steps.
- `init_nettel()`: `arch_initcall()` that runs setup and registers devices.

## Control Flow
Initialization begins in `init_nettel()`, which first calls `nettel_smc91x_init()`. That helper changes PADDR state, toggles PP data lines to remap one SMC device away from the overlapping power-on decode window, adjusts chip-select timing, enables autovectoring for both IRQs, and writes MAC addresses from flash or the fallback default. Only then does `init_nettel()` register both platform devices.

## Dependencies
The file depends on legacy ColdFire GPIO shadow helpers such as `mcf_setppdata()`, autovector support from `intc.c`, NETtel register definitions, and the `smc91x` platform driver.

## Integration Points
This board file layers on top of generic ColdFire BSP support and exposes the final result to the `smc91x` network driver. It also assumes flash-resident MAC addresses at fixed offsets.

## Risks
The overlapping-address remap is hardware-specific and must run before any other access to the devices. Wrong flash MAC contents are partly handled, but all-`0xffff` is the only invalid pattern checked. A typo in the timing or remap sequence would break one or both network ports completely.

## Test/Build Signals
- Built for `CONFIG_NETtel` and `CONFIG_CLEOPATRA`.
- Runtime validation includes successful probe of two `smc91x` devices and correct MAC addresses being visible after boot.
- No self-tests exist.
