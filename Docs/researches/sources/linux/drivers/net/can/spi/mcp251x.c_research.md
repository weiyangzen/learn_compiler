# Research: sources/linux/drivers/net/can/spi/mcp251x.c

## Purpose
This file implements the classic CAN SPI driver for Microchip MCP2510, MCP2515, and MCP25625 controllers. It provides SPI register access, CAN frame TX/RX, GPIO exposure for selected pins, netdevice operations, IRQ handling, power management, and SPI probe/remove.

## Important APIs/data structures
`struct mcp251x_priv` contains embedded `can_priv`, netdev/SPI pointers, model id, SPI buffers, queued TX skb, workqueue, restart/suspend flags, regulators, clock, and optional `gpio_chip` state. Major functions include `mcp251x_hw_reset()`, `mcp251x_hw_wake()`, `mcp251x_setup()`, `mcp251x_set_normal_mode()`, `mcp251x_can_ist()`, `mcp251x_open()`, and `mcp251x_can_probe()`.

## Control flow
Probe reads clock data, allocates a CAN netdevice, configures SPI speed and buffers, enables power, creates workqueue, resets/probes the chip, puts it to sleep, registers the CAN device, and optionally registers GPIOs. Open enables transceiver power, requests a threaded IRQ, wakes the chip, configures RX filters/bittiming, enters operating mode, and wakes the queue. TX queues a work item that formats a frame into TX buffer 0 and issues RTS. The IRQ thread services RX buffers, clears interrupt/error flags, updates CAN state, reports overflow/error frames, completes TX echo, and handles bus-off. Suspend powers down and resume restores state through restart work.

## Dependencies
It depends on SPI, clocks, regulators, optional GPIOLIB, threaded IRQs, workqueues, iopoll helpers, netdevice/ethtool, and SocketCAN core/dev helpers.

## Integration points
It binds through OF compatibles `microchip,mcp2510`, `microchip,mcp2515`, `microchip,mcp25625` or matching SPI IDs. It exposes standard SocketCAN operations and, with `gpio-controller`, exposes TXnRTS inputs and RXnBF outputs through gpiolib.

## Risks
Older MCP2510 uses slower per-register paths and manual RX flag clearing, so model detection is behaviorally important. IRQ free during open error is carefully delayed to avoid deadlock with `mcp_lock`. Half-duplex SPI controllers require alternate read paths. Only one TX echo slot is used, so TX busy state must remain consistent across errors, suspend, and bus-off.

## Test/build signals
Build under `CONFIG_CAN_MCP251X` with and without `CONFIG_GPIOLIB` validates optional paths. Runtime tests should cover probe reset defaults, normal/listen/loopback modes, RX buffer 0/1, TX completion, RX overflow, bus-off without auto-restart, GPIO registration, and suspend/resume.
