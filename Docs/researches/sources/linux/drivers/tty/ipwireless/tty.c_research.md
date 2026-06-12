# Research: sources/linux/drivers/tty/ipwireless/tty.c

## Purpose

`tty.c` implements the IPWireless tty-facing devices. It registers the `ttyIPWp` dynamic tty driver, creates modem, monitor, and optional raw RAS tty minors per PCMCIA card, moves tty writes into the hardware packet sender, delivers hardware data into tty flip buffers, and exposes modem/PPP control ioctls.

## Important APIs/Data Structures

- `struct ipw_tty` wraps a `tty_port` plus IPWireless-specific state: minor index, hardware pointer, primary/secondary channel indexes, tty type, network pointer, cached control lines, mutex, and queued transmit-byte count.
- TTY type constants are `TTYTYPE_MODEM`, `TTYTYPE_MONITOR`, and `TTYTYPE_RAS_RAW`.
- Minor layout uses 24 minors in three ranges of 8: modem, monitor, and raw RAS. Raw RAS is hidden unless `ipwireless_loopback` is set.
- `tty_ops` implements open, close, hangup, write, write_room, ioctl, chars_in_buffer, modem-control get/set, and serial-info get/set.
- Public functions include `ipwireless_tty_init()`, `ipwireless_tty_release()`, `ipwireless_tty_create()`, `ipwireless_tty_free()`, `ipwireless_tty_received()`, `ipwireless_tty_is_modem()`, and `ipwireless_tty_notify_control_line_change()`.

## Control Flow

`ipwireless_tty_init()` allocates and registers a dynamic raw serial tty driver named `ttyIPWp`. During card setup, `ipwireless_tty_create()` finds a free minor slot and calls `add_tty()` three times: modem on the dialler channel with RAS as a secondary channel, monitor on the dialler channel, and raw RAS on the RAS channel. Each tty is registered with the tty core and associated with the network channel table.

Opening a tty stores the `ipw_tty` in `tty->driver_data`, increments the port count, and for modem ttys schedules PPP online via `ipwireless_ppp_open()`. Closing and hangup decrement the count; the final close clears the tty pointer and schedules PPP offline for modem ttys.

Writes check available transmit room against `IPWIRELESS_TX_QUEUE_SIZE - tx_bytes_queued`, send a packet on `IPW_CHANNEL_RAS` with `ipwireless_send_packet()`, and update queued-byte accounting. Completion callbacks decrement queued bytes. Incoming data from network/hardware is inserted into the tty flip buffer in `ipwireless_tty_received()`.

Modem-control ioctls translate IPWireless control-line bits to `TIOCM_*` values, set RTS/DTR on primary and secondary channels, and expose `PPPIOCGCHAN`, `PPPIOCGUNIT`, `FIONREAD`, and `TCFLSH` behavior for modem ttys.

## Dependencies

- Linux tty core: `tty_driver`, `tty_port`, flip buffers, dynamic device registration, hangups, serial-info hooks, and tty operations.
- Linux PPP ioctl constants for modem tty integration.
- IPWireless network layer for PPP lifecycle, PPP channel/unit lookup, and channel association.
- IPWireless hardware layer for `ipwireless_send_packet()`, `ipwireless_set_RTS()`, `ipwireless_set_DTR()`, and control-line constants.

## Integration Points

- `main.c` calls init/release at module load/unload and create/free per card.
- `network.c` calls `ipwireless_tty_received()`, `ipwireless_tty_notify_control_line_change()`, and `ipwireless_tty_is_modem()`.
- The hardware layer receives tty writes as RAS-channel packets and receives RTS/DTR changes from tty modem-control operations.
- Userspace sees `ttyIPWp*` devices and can attach PPP tooling through the modem tty.

## Risks

- Several comments flag uncertain tty locking around write-room, modem-control, ioctl, and forced hangup paths.
- `ipw_write_packet_sent_callback()` adjusts `tx_bytes_queued` without taking `ipw_tty_mutex`, while write-side accounting is mutex-protected.
- `secondary_channel_idx` is an unsigned int but uses `-1` as a sentinel; comparisons work through unsigned conversion but are easy to misuse.
- `ipwireless_tty_create()` can leak already added tty objects if a later `add_tty()` fails before returning `NULL`.
- Raw RAS minors are registered internally even when hidden by `get_tty()`/`loopback`, so visibility and association behavior depend on module parameter semantics.

## Test/Build Signals

- Build requires tty core, PPP ioctl definitions, and the IPWireless hardware/network interfaces.
- Runtime signals include `ttyIPWp` driver registration, per-device registration logs for modem/monitor/raw devices, and clean deregistration logs during detach.
- Functional checks should cover open/close PPP transitions, modem-control changes on primary and secondary channels, write-room accounting under completion callbacks, hidden raw RAS behavior when `loopback=0`, and DCD-triggered hangup.
