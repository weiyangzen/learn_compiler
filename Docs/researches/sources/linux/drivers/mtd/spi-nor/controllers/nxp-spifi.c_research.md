# Research: sources/linux/drivers/mtd/spi-nor/controllers/nxp-spifi.c

## Purpose
`nxp-spifi.c` is a platform driver for the NXP LPC SPI Flash Interface controller. It provides SPI NOR controller operations using SPIFI command mode for register/program/erase operations and memory mode for fast reads.

## Important APIs/Data Structures
- Register macros define SPIFI control, command, address, data, memory-command, and status fields.
- `struct nxp_spifi` stores device pointers, clocks, command and memory MMIO bases, embedded `struct spi_nor`, memory-mode state, and the precomputed memory-read command.
- `nxp_spifi_controller_ops` supplies read_reg, write_reg, read, write, and erase operations.
- `nxp_spifi_setup_memory_cmd()` precomputes the SPIFI memory-mode command from SPI NOR read protocol, opcode, dummy cycles, and address width.

## Control Flow
Probe allocates controller state, maps `spifi` and `flash` resources, enables `spifi` and `reg` clocks, resets the hardware, clears IDATA and MCMD, finds the first available flash child, and configures it. Flash setup reads bus-width and SPI mode properties, programs the control register, attaches controller ops to the embedded `spi_nor`, performs a dummy ID read workaround, scans the NOR, computes the memory-read command, and registers the MTD device.

Register operations force command mode, issue an opcode-only SPIFI command, stream data through `SPIFI_DATA`, and wait for command completion. Reads enter memory mode and copy directly from the mapped flash window. Program and erase operations force command mode, write the target address, issue the programmed opcode with address frame length, stream program data when needed, and wait for completion. Remove unregisters the MTD device.

## Dependencies
The file depends on OF platform probing, named MMIO resources, enabled clocks, SPI mode property definitions, SPI NOR core APIs, MTD registration, and polling helpers.

## Integration Points
It binds to `nxp,lpc1773-spifi` and builds from `CONFIG_SPI_NXP_SPIFI`. It exposes the single child flash as an MTD device via SPI NOR scan and `mtd_device_register()`.

## Risks
Only the first available child flash node is configured. Poll timeouts are short and expressed in microseconds, so slow hardware or clock issues can fail operations. Memory mode supports only `1-1-1`, `1-1-2`, and `1-1-4` read protocols and address lengths one through four. Unsupported SPI modes other than mode 0 and mode 3 fail setup.

## Test/Build Signals
Build tests should enable `CONFIG_SPI_NXP_SPIFI` on LPC18xx and `COMPILE_TEST` targets. Runtime tests should cover missing resources/clocks, absent child flash, SPI mode 0 and 3, invalid bus widths, dummy ID read behavior, command/memory mode transitions, direct memory reads, page program, erase, timeout handling, and MTD unregister on remove.
