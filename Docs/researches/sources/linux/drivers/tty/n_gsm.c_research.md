# Research: sources/linux/drivers/tty/n_gsm.c

## Purpose

`n_gsm.c` implements the `N_GSM0710` tty line discipline for the GSM 07.10/3GPP 27.010 multiplexing protocol. It attaches to a real tty carrying a modem link, frames and deframes GSM mux packets, maintains DLCI link state, exposes per-DLCI virtual tty devices named `gsmtty`, and can convert a DLCI into a point-to-point IP network device. It supports basic and advanced framing, UI/UIH data frames, DLCI parameter negotiation, virtual modem status, flow control, keep-alive probes, and mux-wide configuration ioctls.

## Important APIs and Data Structures

- `struct gsm_mux` is the per-line-discipline mux instance. It owns the backing tty, receive parser state, framing buffers, DLCI table, control command timers, keep-alive timer, transmit work item, control/data transmit queues, config values from `struct gsm_config`, and statistics counters for malformed frames and FCS/size errors.
- `struct gsm_dlci` is one logical mux channel. It tracks the DLCI address, state (`DLCI_CLOSED`, `DLCI_WAITING_CONFIG`, `DLCI_CONFIGURE`, `DLCI_OPENING`, `DLCI_OPEN`, `DLCI_CLOSING`), mode, tty port, transmit FIFO, packet skb queue, modem bits, convergence/adaption mode, MTU, frame type, throttling flags, and an optional `net_device`.
- `struct gsm_msg` is an outbound mux frame container used by the tx scheduler. It carries the DLCI address, control byte, payload length, and an inline frame buffer with header/FCS space.
- `struct gsm_control` serializes one outstanding DLCI 0 control command and is completed by `gsm_control_response()` or timed out by `gsm_control_retransmit()`.
- `struct gsm_dlci_param_bits` maps the PN command byte layout and is encoded/decoded with `FIELD_PREP`, `FIELD_GET`, and little-endian helpers.
- The module registers `tty_ldisc_packet` as line discipline `N_GSM0710`, allocates a dynamic `gsmtty` driver with `GSM_TTY_MINORS`, and registers per-mux tty devices for DLCIs 1 through 63 except reserved lines 62/63.
- User-facing ioctls include `GSMIOC_GETCONF`, `GSMIOC_SETCONF`, `GSMIOC_GETFIRST`, `GSMIOC_GETCONF_EXT`, `GSMIOC_SETCONF_EXT`, `GSMIOC_GETCONF_DLCI`, `GSMIOC_SETCONF_DLCI`, `GSMIOC_ENABLE_NET`, `GSMIOC_DISABLE_NET`, and `TIOCMIWAIT`.

## Control Flow

Module init registers the `N_GSM0710` line discipline and a dynamic raw tty driver. `gsmld_open()` requires `CAP_NET_ADMIN`, allocates a `gsm_mux`, attaches it to the tty, stores the old input flags, disables tty-level XON/XOFF handling for explicit mux handling, and waits for userspace configuration. `gsm_config()` or `gsm_config_ext()` validates configuration, optionally cleans up an existing mux, activates DLCI 0 via `gsm_activate_mux()`, registers virtual devices, and starts SABM if the local side is the initiator.

Receive flow enters through `gsmld_receive_buf()`. Normal bytes are passed to either `gsm0_receive()` for basic option framing or `gsm1_receive()` for advanced option framing. These parsers accumulate address, control, length, payload, and FCS state, handle byte stuffing and XON/XOFF in advanced mode, and call `gsm_queue()` when a complete frame is valid. `gsm_queue()` validates FCS, resolves the DLCI, handles SABM/DISC/UA/DM link commands, dispatches UI/UIH payloads to either `gsm_dlci_command()` for DLCI 0 or `gsm_dlci_data()` for data DLCIs, and increments malformed/open error counters on invalid transitions.

DLCI 0 control payloads are decoded by `gsm_dlci_command()`. Incoming commands are handled by `gsm_control_message()`, which supports close down, test, mux flow on/off, modem status, remote line status, power saving response, and PN parameter negotiation. Responses complete `gsm_control` operations, drive PN state transitions, or reset keep-alive retry state.

Transmit flow starts from virtual tty writes, network xmit, modem status changes, control commands, or link commands. Byte-stream tty data is queued in a per-DLCI `kfifo`; framed network data is queued as skbs. `gsm_dlci_data_kick()` and `gsm_dlci_data_sweep()` build `gsm_msg` frames up to transmit watermarks. `__gsm_data_queue()` prepends address/control/length, computes FCS, routes control-channel frames ahead of normal data, and schedules `gsmld_write_task()`. The worker calls `gsm_data_kick()`, which sends control frames first, honors mux-level FCOFF flow control, sends valid open-DLCI data frames through `gsm_send_packet()`, and writes final bytes to the backing tty through `gsmld_output()`.

Link lifecycle is timer-driven. `gsm_dlci_begin_open()` optionally sends PN before SABM, sets retry counts, and arms T1. `gsm_dlci_t1()` retransmits PN/SABM/DISC or closes on retry exhaustion. `gsm_dlci_open()` clears throttling, starts keep-alive for DLCI 0, sends initial modem status for data DLCIs, wakes waiters, and kicks pending data. `gsm_dlci_begin_close()` sends DISC and `gsm_dlci_close()` hangs up tty ports, clears queues, stops keep-alive on DLCI 0, marks mux death, and wakes all waiters.

Virtual tty flow uses `gsmtty_install()`, `gsmtty_open()`, `gsmtty_write()`, close/hangup, modem ioctls, throttle/unthrottle, and break control. Network mode is entered with `GSMIOC_ENABLE_NET`, which reconfigures the DLCI to adaption 3 or 4, replaces its data callback with `gsm_mux_rx_netchar()`, and registers a point-to-point IP `net_device`.

## Dependencies

The file depends heavily on the tty core (`tty_struct`, `tty_ldisc_ops`, `tty_driver`, `tty_port`, wait queues, tty buffering, termios, hangup, throttle, write wakeup), Linux timers and workqueues, krefs, spinlocks and mutexes, `kfifo`, skbuff queues, netdevice registration, user-copy helpers, bitfield helpers, nospec array indexing, and the GSM mux UAPI in `linux/gsmmux.h`. It calls shared tty helpers from `tty.h`, including `n_tty_ioctl_helper()`.

## Integration Points

- Line discipline integration: attaches to an existing tty as `N_GSM0710` and uses the underlying tty driver's `write`, write room, and wakeup behavior.
- Virtual tty integration: registers `gsmtty` devices dynamically, maps mux number and DLCI to tty minor numbers, and implements `tty_operations` for per-DLCI user access.
- Network integration: creates `gsm%d` or caller-named netdevs for IP-over-DLCI mode and exchanges skbs with the GSM framing scheduler.
- UAPI integration: all mux, DLCI, and network configuration is controlled through GSM ioctls, plus standard modem status ioctls.
- Flow-control integration: maps GSM virtual modem bits to Linux `TIOCM_*`, handles tty throttle/unthrottle, XON/XOFF in advanced mode, FCON/FCOFF commands, and DLCI-level constipated state.

## Risks

Lifetime and locking are the main risks. The file itself notes unresolved lifetime and locking issues around mux/DLCI objects and tty opens versus mux shutdown. DLCIs are long-lived and freed through tty port destruction, while muxes use a global array plus krefs; misuse can race virtual tty operations, network teardown, timers, and line discipline close. Control locking serializes one outstanding control command, so blocking waits and timer completions must not lose wakeups. Transmit accounting through `tx_bytes` is shared by control and data queues and must stay consistent on partial writes, `-ENODEV`, cleanup, and flow-stop cases. Parser state machines must reject oversize frames and malformed EA/FCS sequences without desynchronizing. Network mode mutates DLCI adaption and data callbacks, making close and disable paths sensitive to ordering. Capability checks are present for ldisc attach and net creation, but ioctls still process user-provided sizes, reserved fields, channel numbers, and interface names.

## Test and Build Signals

Build coverage should include the tty driver, line discipline, netdevice, timer/workqueue, and UAPI paths with `CONFIG_N_GSM` enabled. Useful runtime signals are successful registration of `N_GSM0710`, dynamic `gsmtty` driver creation, `GSMIOC_SETCONF` activation, opening DLCI 0 and data DLCIs, `GSMIOC_GETFIRST` returning the first virtual tty minor, virtual tty read/write over a modem or pty-backed test link, and `GSMIOC_ENABLE_NET` creating a netdev with IP traffic passing. Error-path tests should exercise invalid config ranges, reserved DLCIs, frame FCS failures, oversized frames, PN rejection, keep-alive timeout, tty hangup while DLCIs are open, FCON/FCOFF flow control, throttling, close/reopen, and module unload with active virtual ttys or netdevs.
