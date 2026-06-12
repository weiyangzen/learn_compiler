# Research: sources/linux/drivers/net/can/sun4i_can.c

## Purpose
`sun4i_can.c` is a platform SocketCAN driver for Allwinner CAN controllers found on A10/A20/R40/D1 style SoCs. It maps memory registers, controls clocks/resets, configures bit timing and acceptance filters, transmits and receives classic CAN frames, and reports controller errors to the CAN stack.

## Important APIs/data structures
The driver centers on `struct sun4ican_priv`, which stores `can_priv`, MMIO base, clock, optional reset control, command-register spinlock, and acceptance-filter offset. Variant data is represented by `struct sun4ican_quirks`. Important functions include `sun4ican_probe()`, `sun4ican_open()`, `sun4ican_close()`, `sun4i_can_start()`, `sun4i_can_stop()`, `sun4ican_start_xmit()`, `sun4i_can_rx()`, `sun4i_can_err()`, and `sun4i_can_interrupt()`.

## Control flow
Probe obtains variant quirks from OF match data, optional reset, clock, IRQ, and MMIO resource, allocates a CAN netdevice, fills CAN capabilities, then registers it. Open calls `open_candev()`, requests the IRQ, deasserts reset, enables the clock, starts the controller, and starts the queue. Start enters reset mode, installs accept-all filters, clears errors, enables interrupts, applies loopback/listen-only modes and bit timing, then exits reset mode. The ISR drains pending interrupts, handles TX completion, drains RX buffers, emits error skbs, and acknowledges interrupt bits.

## Dependencies
It depends on platform device/OF APIs, MMIO accessors, clock and reset frameworks, Linux CAN dev/error helpers, ethtool timestamp info, IRQ APIs, and netdevice APIs.

## Integration points
The platform driver binds OF compatibles for Allwinner A10, A20, R40, and D1 CAN nodes. It exposes `net_device_ops`, `do_set_mode`, `do_get_berr_counter`, and ethtool timestamp info through SocketCAN.

## Risks
Register mode transitions are polled with retry limits and can time out. The command register is write-only and protected by a spinlock. RX overrun recovery briefly resets controller mode, which can disturb live traffic. Variant acceptance-filter offsets must match hardware.

## Test/build signals
Build requires the CAN platform driver configuration and OF/platform support. Runtime signals include successful platform probe, `ip link` bring-up, TX completion interrupts waking the queue, RX packet counters increasing, accurate bus error/bus-off reporting, and suspend-free close/open cycles with clock/reset sequencing intact.
