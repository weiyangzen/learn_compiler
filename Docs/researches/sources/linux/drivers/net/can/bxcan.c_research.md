# Research: sources/linux/drivers/net/can/bxcan.c

## Purpose
This file implements the STM32 bxCAN SocketCAN driver. It manages one bxCAN instance, including shared filter-bank programming through a syscon regmap, three hardware TX mailboxes, FIFO RX offload, CAN error/state handling, power management, and platform probing.

## Important APIs/data structures
`struct bxcan_regs` models the controller register layout, including control/status, TX mailboxes, and RX FIFO mailboxes. `struct bxcan_priv` embeds `struct can_priv`, `struct can_rx_offload`, device/netdev pointers, MMIO registers, shared filter regmap, RX/TX/SCE IRQ numbers, clock, configuration enum, RMW spinlock, TX head/tail counters, and a timestamp cache.

Main callbacks are `bxcan_open()`, `bxcan_stop()`, `bxcan_start_xmit()`, `bxcan_do_set_mode()`, `bxcan_get_berr_counter()`, `bxcan_probe()`, `bxcan_remove()`, suspend/resume, and the RX/TX/state-change IRQ handlers.

## Control flow
Probe maps registers, looks up the shared `st,gcan` regmap, determines single/dual primary/secondary filter ownership from device-tree properties, gets the clock and named IRQs, allocates a CAN netdev, sets bit timing and ctrlmode support, adds FIFO RX offload, and registers the device.

Open enables the clock, opens the CAN device, enables RX offload, requests RX/TX/SCE IRQs, starts the chip, and starts the netdev queue. Chip start resets the hardware, leaves sleep, enters init, configures MCR and bit timing including loopback/listen-only modes, installs accept-all filters for the instance, resets TX counters, leaves init, primes the last-error-code field, enables interrupts, and sets the CAN state active. TX fills the next mailbox, queues echo skb, advances the TX ring, and sets `TXRQ`. IRQs separately drain RX FIFO, complete TX echo, and report error state/bus errors.

## Dependencies
The driver depends on platform devices, OF, MMIO, named interrupts, clocks, syscon/regmap for shared filters, SocketCAN core, `can_rx_offload`, and PM helpers.

## Integration points
Kconfig `CAN_BXCAN` selects `CAN_RX_OFFLOAD`, and the top-level CAN Makefile builds `bxcan.o`. Device tree compatible `st,stm32f4-bxcan`, `st,gcan`, and primary/secondary properties provide instance wiring. SocketCAN netlink controls bitrate and ctrlmodes.

## Risks
Filter banks are shared between bxCAN instances, so regmap programming and primary/secondary selection are critical. TX ring accounting over only three mailboxes depends on memory barriers around queue stop/wake. Error reporting uses a cached timestamp from RX reads for error skbs. Suspend/resume only handles running devices and must preserve queue/device state correctly.

## Test/build signals
Build signals include `CONFIG_CAN_BXCAN` with `ARCH_STM32` or `COMPILE_TEST`. Runtime signals should cover single and dual-instance device-tree setups, named IRQ acquisition, bitrate and loopback/listen-only modes, RX FIFO delivery, TX echo on all mailboxes, bus error reporting with and without `CAN_CTRLMODE_BERR_REPORTING`, bus-off recovery, suspend/resume, and module removal.
