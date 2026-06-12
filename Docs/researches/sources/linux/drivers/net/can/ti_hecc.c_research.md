# Research: sources/linux/drivers/net/can/ti_hecc.c

## Purpose
`ti_hecc.c` is a platform SocketCAN driver for TI High End CAN Controller hardware. It programs HECC registers and mailboxes, uses timestamped CAN RX offload for receive delivery, manages priority-based TX mailboxes, and reports bus/error state changes.

## Important APIs/data structures
The main private object is `struct ti_hecc_priv`, containing `can_priv`, `can_rx_offload`, netdevice, clock, MMIO regions for HECC registers/RAM/mailboxes, interrupt-line selection, mailbox lock, TX head/tail counters, and optional transceiver regulator. Important functions include `ti_hecc_probe()`, `ti_hecc_open()`, `ti_hecc_close()`, `ti_hecc_start()`, `ti_hecc_stop()`, `ti_hecc_xmit()`, `ti_hecc_mailbox_read()`, `ti_hecc_interrupt()`, `ti_hecc_error()`, and suspend/resume handlers.

## Control flow
Probe maps three named resources, gets IRQ and clock, sets CAN callbacks, configures RX offload mailbox range, and registers the CAN netdevice. Open requests a shared IRQ, enables the transceiver, opens the CAN device, starts hardware, enables RX offload, and starts the queue. Start resets/configures bit timing, sets RX mailboxes from the top down, enables TX mailbox interrupts, configures overwrite protection, and enables global interrupts. TX uses a descending priority/head counter to pick mailboxes and queue echo skbs. The ISR handles bus state, TX acknowledgements, RX pending mailbox offload, and interrupt acknowledgement.

## Dependencies
It depends on platform/OF APIs, three MMIO resource windows, clock framework, regulator framework, CAN dev/error/rx-offload helpers, IRQ APIs, and ethtool timestamp info.

## Integration points
The driver binds `ti,am3517-hecc`. It integrates with SocketCAN through netdevice ops, `do_set_mode`, `do_get_berr_counter`, `can_rx_offload_add_timestamp()`, and optional PM callbacks.

## Risks
Mailbox enable (`CANME`) updates require locking. TX head/tail arithmetic combines mailbox number and priority; mistakes can stall the queue or overwrite active mailboxes. RX last-mailbox overrun handling intentionally discards possibly inconsistent frames. Bus-off disables interrupts and relies on CAN core recovery.

## Test/build signals
Useful signals include successful registration with valid MMIO regions, CAN traffic ordered by timestamps, TX queue stop/wake under mailbox pressure, proper bus-off/error-warning/error-passive notifications, no mailbox "BUG" logs, and clean suspend/resume when `CONFIG_PM` is enabled.
