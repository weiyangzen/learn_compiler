# Research: sources/linux/drivers/tty/serial/Makefile

## Purpose
This Makefile maps top-level serial Kconfig symbols to the serial core, early console objects, the 8250 subdirectory, and non-8250 UART driver objects. It defines build ordering for shared ttyS minor-space drivers and wires the Altera serial drivers into Kbuild.

## Important APIs And Data Structures
- `obj-$(CONFIG_SERIAL_CORE) += serial_base.o` builds the serial core composite from `serial_core.o`, `serial_base_bus.o`, `serial_ctrl.o`, and `serial_port.o`.
- Early console objects include `earlycon.o`, `earlycon-semihost.o`, and `earlycon-riscv-sbi.o`.
- Several SPARC serial drivers are intentionally listed before the 8250 directory because they share `ttySx` minor-number space.
- `obj-y += 8250/` always descends into the 8250 subdirectory; that subdirectory decides what to build from its own Kconfig symbols.
- `obj-$(CONFIG_SERIAL_ALTERA_JTAGUART) += altera_jtaguart.o` and `obj-$(CONFIG_SERIAL_ALTERA_UART) += altera_uart.o` wire the two Altera drivers.
- `obj-$(CONFIG_SERIAL_MCTRL_GPIO) += serial_mctrl_gpio.o` provides optional GPIO modem-control support.

## Control Flow
Kbuild includes objects conditionally according to each `CONFIG_*` value. Composite rules build shared objects first, then the Makefile orders certain SPARC drivers before 8250 to preserve stable console/minor behavior. The 8250 directory is visited unconditionally from this level, while individual 8250 outputs remain conditional inside `8250/Makefile`.

## Dependencies
- Consumes symbols defined in `drivers/tty/serial/Kconfig` and the sourced `8250/Kconfig`.
- Uses standard Kbuild object-list and composite-object syntax.
- Ordering comments document dependency on ttyS minor-number allocation behavior, not just link mechanics.

## Integration Points
- The shared serial core must be present for almost every driver that selects `SERIAL_CORE`.
- Altera JTAG UART and Altera UART source files are integrated here rather than under the 8250 subdirectory because they are not 8250-compatible drivers.
- The 8250 family gets a dedicated subdirectory boundary but is part of the same top-level serial build.
- KGDB serial console support is built from this directory through `kgdboc.o`.

## Risks
- Build ordering affects device naming for drivers sharing ttyS minor space; moving the SPARC or 8250 entries can alter console device names.
- Adding a Kconfig entry without a matching `obj-*` line prevents a selected driver from compiling.
- Unconditional descent into `8250/` is harmless only because that subdirectory guards its objects properly.
- Static object mappings can hide naming mismatches between Kconfig help text, module aliases, and produced modules.

## Test/Build Signals
- Build signal: `CONFIG_SERIAL_CORE` should produce `serial_base.o` with all listed core components.
- Build signal: `CONFIG_SERIAL_EARLYCON` and semihost/RISC-V variants should add their corresponding early console objects.
- Build signal: enabling `CONFIG_SERIAL_ALTERA_JTAGUART` or `CONFIG_SERIAL_ALTERA_UART` should compile the matching source file from this work item.
- Build signal: enabling any 8250 symbol should be handled through the unconditional `8250/` descent plus conditional entries in the 8250 Makefile.
