# Research: sources/linux/arch/mips/alchemy/board-mtx1.c

## Purpose
This file implements 4G Systems MTX-1 board support on Au1500. It initializes board pinmux and GPIO policy, installs restart and power-off hooks, and registers flash, PCI, watchdog, LED, key, and Ethernet configuration data.

## Important APIs/Data Structures
The main entry points are `board_setup()` and the `arch_initcall` `mtx1_register_devices()`.
Important structures include software-node groups for `gpio-keys` and `leds-gpio`, the `platform_device_info` for the watchdog, the fixed `mtd_partition` table for flash, the `alchemy_pci_platdata` with both IRQ and IDSEL callbacks, and the `au1000_eth_platform_data` override passed to `au1xxx_override_eth_cfg()`.

## Control Flow
`board_setup()` programs pin function registers, sets board GPIO defaults, optionally powers the USB switch, lights the green LED, and installs reboot and power-off callbacks. `mtx1_register_devices()` then sets interrupt trigger types for board GPIO interrupts, overrides MAC0 PHY search behavior, registers the `alchemy-gpio2` software node, adds the PCI host and flash devices, and finally creates the LED, watchdog, and key devices using software nodes and `platform_device_register_full()`.

## Dependencies
It depends on Alchemy GPIO and system-register helpers, the Alchemy PCI host driver, physmap flash, software-node and GPIO property infrastructure, the generic `gpio-keys` and `leds-gpio` drivers, and the Au1000 Ethernet driver.

## Integration Points
The software-node names and GPIO references bind this board file to the generic GPIO chip registered elsewhere. PCI routing is delegated through `alchemy-pci`. Ethernet tuning is passed into the generic Alchemy platform code via `au1xxx_override_eth_cfg()`.

## Risks
Most configuration is hard-coded and assumes exact wiring. The proprietary CardBus IDSEL suppression path toggles a GPIO with short `udelay()` windows, which is timing-sensitive. Error handling is best-effort: some helper registration failures only log errors and do not unwind earlier partial setup.

## Test/Build Signals
`CONFIG_MIPS_MTX1` causes this file to build. Runtime validation includes visible LED devices, a `gpio-keys` device with one button, a watchdog platform device, flash partitions, and the PCI host appearing early in boot.
