# Research: sources/linux/drivers/net/can/at91_can.c

## Purpose
This file implements the SocketCAN netdevice driver for Atmel AT91 on-chip CAN controllers, covering AT91SAM9263 and AT91SAM9X5 variants. It configures hardware mailboxes, bit timing, TX/RX paths, interrupt handling, error reporting, platform probing, and a SAM9263-specific sysfs control.

## Important APIs/data structures
`struct at91_priv` embeds `struct can_priv` first, then `struct can_rx_offload`, mapped register base, clock, PHY, mailbox TX head/tail counters, device-type data, and `mb0_id`. `struct at91_devtype_data` describes RX mailbox range, TX mailbox count shift, and SoC type.

Important callbacks include `at91_open()`, `at91_close()`, `at91_start_xmit()`, `at91_set_mode()`, `at91_get_berr_counter()`, `at91_irq()`, and platform `at91_can_probe()`/`at91_can_remove()`. The driver registers `at91_netdev_ops`, `at91_ethtool_ops`, OF/platform match tables, and optional `mb0_id` sysfs attribute.

## Control flow
Probe obtains match data, clock, MMIO resource, IRQ, optional transceiver PHY, allocates a CAN netdev, initializes CAN timing and RX offload, optionally attaches the `mb0_id` sysfs group, and registers the netdev. Open powers the PHY, opens the CAN device, enables the clock, requests the IRQ, starts the chip, enables RX offload, and starts the queue.

`at91_chip_start()` disables interrupts and the controller, programs bit timing, configures RX/TX mailboxes, enables listen-only when requested, sets CAN state active, and enables RX and error interrupts. TX writes a CAN frame into the next TX mailbox, queues echo skb, advances the priority/mailbox counter, stops the queue if needed, and enables the mailbox interrupt. IRQ handling drains RX mailboxes through timestamped RX offload, completes TX echo, and reports line or frame errors as CAN error skbs.

## Dependencies
The driver depends on platform devices, MMIO, clocks, optional PHY transceivers, SocketCAN core helpers, `can_rx_offload`, netdevice APIs, IRQs, and optional OF match data.

## Integration points
Kconfig symbol `CAN_AT91` selects `CAN_RX_OFFLOAD`, and the top-level Makefile builds `at91_can.o`. Device tree compatibles and platform IDs select the correct mailbox layout. SocketCAN netlink supplies bit timing and restart mode. The SAM9263 `mb0_id` sysfs file configures the disabled first mailbox acceptance id while the netdev is down.

## Risks
Mailbox indexing differs by SoC, so TX/RX masks and echo indexes are sensitive. TX head embeds both mailbox and priority, with wraparound requiring queue stop until completions catch up. Some status bits are clear-on-read, so IRQ accumulation in `reg_sr` is important. Bus-off recovery relies on CAN core semantics. The `mb0_id` sysfs attribute must reject changes while the device is up.

## Test/build signals
Build signals include `CONFIG_CAN_AT91`, OF and non-OF platform ID builds, and optional PHY support. Runtime checks should cover open/close, bitrate setup, listen-only, TX echo completion, RX overflow, bus error reporting, bus-off restart, `mb0_id` read/write on SAM9263, and remove cleanup.
