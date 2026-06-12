# Research: sources/linux/drivers/tty/vcc.c

## Purpose
`vcc.c` implements the SPARC sun4v Logical Domain virtual console concentrator driver. It exposes VIO/LDC virtual console channels as TTY devices named `vcc*`, moves data between TTY line disciplines and hypervisor LDC packets, provides sysfs attributes for domain identification and break control, and manages hotplug removal of VCC ports.

## Important APIs/data structures
Key functions include `vcc_probe()`, `vcc_remove()`, `vcc_open()`, `vcc_close()`, `vcc_hangup()`, `vcc_write()`, `vcc_write_room()`, `vcc_chars_in_buffer()`, `vcc_break_ctl()`, `vcc_install()`, `vcc_cleanup()`, `vcc_tty_init()`, `vcc_tty_exit()`, `vcc_init()`, and `vcc_exit()`.

The main data structure is `struct vcc_port`, which embeds `struct vio_driver_state`, a port spinlock, domain name, current `tty`, table index, refcount/exclusive-lock state, removal state, one-packet transmit buffer, `chars_in_buffer`, and RX/TX timers. Global state includes `vcc_tty_driver`, `vcc_table[VCC_MAX_PORTS]`, `vcc_table_lock`, VIO version data, `vcc_ldc_cfg`, sysfs attributes `domain` and `break`, and `vcc_ops`.

## Control flow
Module init first registers the TTY driver, then the VIO driver. Probe allocates a `vcc_port`, initializes VIO state and LDC, reserves a minor index in `vcc_table`, registers a dynamic TTY device, reads the `vcc-domain-name` property, creates sysfs attributes, sets up timers, stores driver data, and brings the VIO port up with RX IRQs temporarily disabled.

Incoming LDC events call `vcc_event()`. Data-ready events invoke `vcc_ldc_read()`, which reads VIO data packets, verifies flip-buffer room, inserts received bytes into the TTY flip buffer, and schedules RX retry if throttled or out of room. Writes buffer up to `VIO_VCC_MTU_SIZE`, call `ldc_write()`, account accepted bytes for TTY guarantees, and schedule the TX timer when the hypervisor cannot accept data immediately. Removal synchronously deletes timers, vhangups an open TTY, takes an exclusive port reference, unregisters the TTY device, tears down LDC/sysfs state, and either frees immediately or defers final free until cleanup clears the TTY.

## Dependencies
The file depends on SPARC VIO and LDC APIs, machine-description properties, TTY core dynamic devices, `tty_port` helpers, flip-buffer APIs, timers, IRQ control, sysfs, module parameters, and termios helpers.

## Integration points
The VIO bus matches devices of type `vcc-port`. The TTY core calls `vcc_ops` for install, open, close, hangup, write, buffer accounting, and break control. Sysfs exposes the remote domain and an administrative break trigger on the VIO device. LDC callbacks drive receive and link-state changes.

## Risks
Lifetime is the main risk: `vcc_table`, nonexclusive references, exclusive references, timers, VIO removal, and TTY cleanup all coordinate port freeing. TX buffering must preserve the TTY guarantee that accepted bytes eventually send or are tracked in `chars_in_buffer`. RX throttling must not drop data when flip buffers lack room. Removal while open depends on synchronous hangup and deferred free. `break_store()` parsing and control packet sending are administrative and must reject invalid input.

## Test/build signals
Build requires the SPARC VIO/LDC environment and TTY core. Runtime signals include VIO probe and remove, creation of `vcc*` nodes, domain sysfs reads, sysfs and ioctl break delivery, guest console input reaching flip buffers, host writes reaching LDC, retry timers after LDC write/read backpressure, hangup control packets, and safe hot-remove while a TTY is open.
