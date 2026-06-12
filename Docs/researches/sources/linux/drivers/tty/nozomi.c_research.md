# Research: sources/linux/drivers/tty/nozomi.c

## Purpose

`nozomi.c` is a PCI tty driver for Option GlobeTrotter/Nozomi HSDPA broadband cards. It maps the card's MMIO region, reads a device-provided configuration table, exposes multiple tty ports per card (`noz*`), moves data between tty FIFOs and card uplink/downlink buffers, handles card interrupts and flow-control tokens, tracks modem control lines, and registers sysfs attributes for card type and open tty count.

## Important APIs and Data Structures

- `enum card_type` distinguishes card memory layouts (`F32_2` and `F32_8`). `enum card_state` tracks probe progress from unknown to enabled, allocated, and ready.
- `enum port_type` defines exposed card ports: modem, diagnostics, application 1, application 2, and control. `enum ctrl_port_type` maps card flow-control messages to those ports.
- Endian-specific `struct config_table`, `struct toggles`, `struct ctrl_dl`, and `struct ctrl_ul` mirror the card's shared-memory control layout.
- `struct port` owns one tty port, uplink FIFO, uplink/downlink buffer addresses and sizes for toggle channels, card control line state, wait queue for modem-status changes, async icount statistics, and back-pointer to `struct nozomi`.
- `struct nozomi` is per-card state: MMIO base, register pointers, cached interrupt enable mask, config table, pci device, five ports, temporary send buffer, spinlock protecting registers and tty-related state, tty index base, card state, and open tty count.
- Global `ndevs[]` maps tty index ranges to cards, and `ntty_driver` is the dynamic tty driver registered by module init.

## Control Flow

Module init allocates a dynamic raw tty driver named `noz`, configures default 115200 8N1 termios, registers tty operations, then registers the PCI driver. Probe (`nozomi_card_init()`) finds a free card slot, allocates `struct nozomi`, enables the PCI device, requests regions, determines card type from BAR resource lengths, maps MMIO, allocates the send buffer and per-port uplink FIFOs, initializes private register pointers and wait queues, disables interrupts, requests the shared IRQ, creates sysfs files, installs the card in `ndevs`, enables RESET interrupts, and registers four user-visible tty ports.

Card initialization is interrupt driven. On RESET, `nozomi_read_config_table()` reads the shared configuration table and checks `NOZOMI_CONFIG_MAGIC`. In first phase it sets up memory, pushes initial upload buffers, clears download tokens, and waits for another reset/config update. In second phase it calculates per-port uplink and downlink memory windows, stores toggle bits, clears flow-control state, enables control downlink interrupts, moves to `NOZOMI_STATE_ALLOCATED`, and later `receive_flow_control()` marks the device ready when the APP2 flow-control token arrives.

Data transmit begins at `ntty_write()`, which queues user bytes into the port's `fifo_ul` and enables the matching uplink interrupt when CTS or port policy allows. The IRQ handler sees uplink tokens and calls `send_data()`, which pulls up to the card buffer size or `SEND_BUF_MAX` from the FIFO, writes a length followed by data to the current uplink channel, wakes tty writers, acknowledges the token via FCR, and toggles channel state where applicable.

Receive flow is also IRQ driven. Downlink tokens call `receive_data()`, which reads the length at the active downlink address, respects tty throttling by disabling downlink interrupts when the tty cannot receive, copies chunks from card memory into the tty flip buffer, records that a flip push is needed, and returns whether the interrupt should be acknowledged. After the spinlock-protected IRQ handling finishes, `interrupt_handler()` pushes flip buffers for ports marked in `dc->flip`.

Flow-control messages are exchanged over the control port. `receive_flow_control()` reads a card `ctrl_dl`, updates per-port modem status and CTS/DSR/RI/DCD counters, enables or disables uplink interrupts based on CTS transitions, wakes `TIOCMIWAIT` waiters, and can transition the device to ready. `send_flow_control()` writes pending DTR/RTS updates one port at a time through the control uplink channel.

TTY operations use `tty_port` helpers. `ntty_install()` only succeeds when the mapped card is ready. `ntty_activate()` enables downlink interrupts and increments open count; shutdown disables them and decrements open count. Writes use the uplink FIFO, write room and chars-in-buffer report FIFO capacity/occupancy, throttle/unthrottle update RTS and downlink interrupt state, modem-control ioctls translate `ctrl_ul`/`ctrl_dl` to `TIOCM_*`, and `TIOCMIWAIT` waits for tracked icount changes.

Remove disables interrupts, hangs up and unregisters tty ports, sends a control token asking the card to resend reset on reload, removes sysfs files, frees IRQ/FIFOs/send buffer/MMIO/PCI regions, clears `ndevs`, disables the PCI device, and frees card state. Module exit unregisters the PCI and tty drivers.

## Dependencies

The file depends on PCI core probing/removal, MMIO mapping and endian-safe register access, shared IRQ handling, tty driver and tty_port APIs, tty flip buffers, kfifo, wait queues, async modem counters, sysfs device attributes, module parameters, spinlocks, sleeps during teardown, and user-visible serial modem control constants.

## Integration Points

- PCI device table matches vendor/device `0x1931:0x000c`.
- Dynamic tty driver exposes up to `NTTY_TTY_MAXMINORS` minors, with `MAX_PORT` tty ports per card and `NOZOMI_MAX_CARDS` cards.
- Sysfs attributes on the PCI device expose `card_type` and `open_ttys`.
- Interrupt enable/identity/flow-control registers (`R_IER`, `R_IIR`, `R_FCR`) and card shared-memory buffers are the hardware integration surface.
- TTY integration includes install/open/close/hangup/write, throttle/unthrottle, modem status, icount retrieval, and `TIOCMIWAIT`.

## Risks

Hardware state and driver state must stay synchronized through toggle bits; out-of-sync uplink or downlink tokens cause error logs and can stop useful processing. The IRQ handler does substantial work under `spin_mutex`, so ordering of MMIO writes, FIFO access, and tty throttling is delicate. `tty_exit()` waits in a loop for `open_ttys` and the source comments call out teardown races with scheduled work or hangup completion. `receive_data()` trusts card-provided lengths within configured buffer assumptions and must avoid overflowing tty flip buffers while handling throttled ttys. Only the modem uplink path has special CTS gating, while other ports enable transmit directly. Global `ndevs[]` index mapping and dynamic tty minors must remain consistent across probe failure paths and removal.

## Test and Build Signals

Build signals include successful compilation with PCI, tty, kfifo, and sysfs support, plus registration of both the tty driver and PCI driver. Probe tests should verify PCI enable, region request, MMIO map, IRQ request, sysfs creation, and tty device registration unwind correctly on each failure label. Runtime hardware or emulator tests should cover RESET first/second phase configuration, APP2-ready transition, open/close port interrupt enable changes, write FIFO draining on uplink interrupts, downlink data into tty reads, tty throttle disabling and unthrottle re-enabling downlink interrupts, modem control changes through `TIOCMGET`/`TIOCMSET`, `TIOCMIWAIT` wakeups and icount updates, card removal while ports are open, and module reload causing the card reset token behavior.
