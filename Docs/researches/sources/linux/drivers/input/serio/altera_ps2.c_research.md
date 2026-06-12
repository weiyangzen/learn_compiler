# Research: sources/linux/drivers/input/serio/altera_ps2.c

## Purpose
Implements a platform serio driver for the Altera University Program PS/2 controller. It exposes the memory-mapped PS/2 port as a `SERIO_8042` serio port.

## Important APIs/Data Structures
`struct ps2if` stores the allocated `serio` port and MMIO base. Main callbacks are `altera_ps2_write()`, `altera_ps2_open()`, `altera_ps2_close()`, and IRQ handler `altera_ps2_rxint()`. The platform driver is `altera_ps2_driver`.

## Control Flow
Probe allocates private data, maps the first MMIO resource, obtains and requests the IRQ, allocates/configures a serio port, registers it, and stores platform driver data. Open drains pending FIFO data and enables receive IRQs by writing to base + 4. The IRQ handler loops while status indicates pending received data and forwards low-byte data with `serio_interrupt()`. Close disables receive IRQs. Remove unregisters the serio port.

## Dependencies
Depends on platform devices, MMIO helpers, IRQ handling, OF matching, and the serio core. It matches `ALTR,ps2-1.0` and `altr,ps2-1.0` compatible strings when OF is enabled.

## Integration Points
The driver registers `SERIO_8042`, allowing standard PS/2 consumers such as keyboard or mouse drivers to bind above it. `CONFIG_SERIO_ALTERA_PS2` in Kconfig and `altera_ps2.o` in the Makefile control build inclusion.

## Risks
The register interface is minimal: base + 0 is used for both status/data and writes, and base + 4 controls RX IRQs. The IRQ loop assumes the upper status bits indicate queued data. No explicit device clock/reset management is present in this file.

## Test/Build Signals
Build signals are `module_platform_driver(altera_ps2_driver)`, OF match table, and `MODULE_ALIAS("platform:altera_ps2")`. Runtime tests should verify MMIO mapping, IRQ request, FIFO drain on open, receive forwarding, write path, and remove-time serio unregister.
