# Research: sources/linux/drivers/tty/serial/8250/Kconfig

## Purpose
This Kconfig file defines the configuration surface for the 8250/16450/16550 serial driver family. It controls the base 8250 driver, console and early console support, DMA, PNP/PCI/PCMCIA integration, extended legacy ISA options, RSA probing, and a large set of platform or bus-specific 8250-compatible drivers.

## Important APIs And Data Structures
- `config SERIAL_8250` is the root tristate. It selects `SERIAL_CORE` and modem-control GPIO support when available.
- Core feature symbols include `SERIAL_8250_PNP`, `SERIAL_8250_16550A_VARIANTS`, `SERIAL_8250_CONSOLE`, `SERIAL_8250_DMA`, `SERIAL_8250_PCILIB`, `SERIAL_8250_PCI`, and `SERIAL_8250_EXAR`.
- Legacy/extended symbols include `SERIAL_8250_EXTENDED`, `SERIAL_8250_SHARE_IRQ`, `SERIAL_8250_DETECT_IRQ`, `SERIAL_8250_RSA`, `SERIAL_8250_MANY_PORTS`, and ISA multiport card options.
- Runtime sizing is configured by `SERIAL_8250_NR_UARTS` and `SERIAL_8250_RUNTIME_UARTS`.
- Platform symbols covered by this work item include `SERIAL_8250_CS`, `SERIAL_8250_RT288X`, `SERIAL_8250_UNIPHIER`, `SERIAL_8250_PXA`, and `SERIAL_8250_TEGRA`.
- `SERIAL_OF_PLATFORM` controls generic device-tree-based probing of compatible 8250 ports.

## Control Flow
Kconfig evaluation starts at `SERIAL_8250`; dependent options become visible or selected based on bus support, architecture support, and expert/extended menus. Console support is restricted to built-in `SERIAL_8250=y` and selects `SERIAL_CORE_CONSOLE` plus `SERIAL_EARLYCON`. Platform driver options generally depend on `SERIAL_8250` and either their target architecture or `COMPILE_TEST`. The final symbol set drives object selection in `drivers/tty/serial/8250/Makefile`.

## Dependencies
- Top-level serial Kconfig sources this file from `drivers/tty/serial/Kconfig`.
- Architecture and bus symbols such as `PCI`, `PCMCIA`, `HAS_IOPORT`, `OF`, `ARCH_TEGRA`, `ARCH_UNIPHIER`, `ARCH_PXA`, `ARCH_MMP`, and several MIPS/Alchemy/Ralink SoC symbols gate driver availability.
- Common serial core symbols are selected here rather than requiring users to pick them manually.
- DMA, GPIO, regmap, firmware, EEPROM, and DesignWare DMA symbols are selected by relevant suboptions.

## Integration Points
- The Makefile maps these symbols directly to `8250.o`, `8250_base.o`, helper objects, and platform/bus-specific modules.
- Top-level serial Kconfig places this entire submenu before non-8250 serial drivers.
- Console command-line behavior documented in help text relies on `SERIAL_8250_CONSOLE` and `SERIAL_EARLYCON`.
- Deprecated non-8250 PXA Kconfig entries in the top-level file select `SERIAL_8250_PXA` when the generic 8250 driver is built in.

## Risks
- Many options use `default SERIAL_8250`, `default y`, or architecture defaults; small dependency changes can alter default kernel builds unexpectedly.
- Console support requires built-in `SERIAL_8250=y`, so module builds cannot provide the early or system console behavior implied by runtime expectations.
- `SERIAL_8250_RUNTIME_UARTS` is ranged by `SERIAL_8250_NR_UARTS`; invalid default or user changes can reduce available ttyS lines for hotplug or firmware-discovered ports.
- Platform options with `COMPILE_TEST` broaden build coverage but may expose dependency gaps on non-target architectures.

## Test/Build Signals
- Build signal: enabling each symbol should select the object listed in the 8250 Makefile.
- Build signal: `SERIAL_8250_CONSOLE=y` should also build early console support and require the base driver built in.
- Build signal: `SERIAL_8250_RSA` should add `8250_rsa.o` to `8250_base`, while `SERIAL_8250_CS`, `SERIAL_8250_PXA`, `SERIAL_8250_TEGRA`, `SERIAL_8250_UNIPHIER`, and `SERIAL_8250_RT288X` should build their respective files.
- Runtime signal: help-text console names and module names should match generated devices/modules, especially `8250`, `serial_cs`, and platform-specific modules.
