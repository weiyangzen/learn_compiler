# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-core.c

## Purpose
`mcp251xfd-core.c` is the main Linux SocketCAN SPI driver for the Microchip MCP2517FD, MCP2518FD, MCP251863, and generic MCP251xFD CAN/CAN-FD controllers. It owns device probing, runtime PM, regulator and clock sequencing, controller reset and mode transitions, CAN bit timing programming, interrupt dispatch, bus error reporting, GPIO support, and netdevice open/stop lifecycle.

## Important APIs/data structures
The central object is `struct mcp251xfd_priv` from `mcp251xfd.h`, embedded behind `alloc_candev()`. This file initializes `can_priv` fields, `mcp251xfd_devtype_data` quirks, `can_bittiming_const`, `can_tdc_const`, `net_device_ops`, `spi_driver`, OF/SPI ID tables, and optional GPIO controller callbacks. Important local APIs include `mcp251xfd_chip_softreset()`, `mcp251xfd_chip_clock_init()`, `mcp251xfd_chip_start()`, `mcp251xfd_chip_stop()`, `mcp251xfd_irq()`, `mcp251xfd_probe()`, and runtime suspend/resume handlers.

## Control flow
Probe validates IRQ, optional RX-INT GPIO, regulators, clock source, SPI speed limits, allocates a CAN netdevice, initializes regmap and CAN RX offload, then calls `mcp251xfd_register()`. Registration powers the chip, soft-resets it, configures clock/PLL, enables runtime PM, detects/fixes the model, registers ethtool/GPIO support, and registers the CAN device. `ndo_open` resumes PM, allocates rings, enables the transceiver, starts timestamps and chip FIFOs, enables offload, creates the TX workqueue, requests the threaded IRQ, enables interrupts, and starts the queue. `mcp251xfd_irq()` repeatedly reads pending status, acknowledges clearable bits, then dispatches RX, TEF, overflow, mode, bus-error, system-error, ECC, and SPI-CRC handlers.

## Dependencies
This file depends on Linux SPI, regmap, PM runtime, CAN dev, CAN RX offload, GPIO, clock, regulator, and device property APIs. It calls sibling MCP251xFD modules for regmap setup, ring allocation/init, RX/TEF handling, timestamps, ethtool, TX, FIFO initialization, and optional devcoredump.

## Integration points
The public integration is a `struct spi_driver` named `mcp251xfd`, OF compatibles, SPI IDs, SocketCAN netdev operations, hardware timestamp hooks, optional GPIO chip registration, and runtime PM callbacks. It also integrates with ethtool through `mcp251xfd_ethtool_init()` and with the kernel CAN recovery flow through `do_set_mode`, `do_get_berr_counter`, and `can_bus_off()`.

## Risks
The file is highly timing- and hardware-sensitive. Risks include incorrect SPI speed calculations, lost interrupt races, stale register reads when the device is bus-off or asleep, ECC recovery corner cases, model autodetection mismatches, and interactions among RX-INT GPIO, XSTBYEN, normal GPIO use, and runtime PM. Error paths must preserve regulator/clock/workqueue/IRQ ordering.

## Test/build signals
Build coverage requires `CONFIG_CAN_MCP251XFD`, SPI, regmap, CAN dev, and optionally `CONFIG_DEV_COREDUMP`. Useful runtime signals are successful probe logs, netdevice registration, `ip link set canX up type can bitrate ... fd on`, ethtool ring/coalesce operations, RX/TX traffic, bus-off recovery, suspend/resume, and lack of IRQ failure dumps.
