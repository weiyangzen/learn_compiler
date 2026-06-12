# Research: sources/linux/drivers/net/slip/slip.c

## Purpose
`slip.c` implements the Linux SLIP line discipline and its matching virtual network devices. It bridges a raw TTY stream to the networking stack by allocating dynamic `sl%d` netdevices, escaping and unescaping SLIP frames, optionally applying CSLIP header compression and SLIP6 printable framing, and exposing legacy SLIP ioctls for mode, compression, keepalive, and outfill control.

## Important APIs/data structures
The main kernel integration tables are `sl_ldisc` for `N_SLIP` TTY line-discipline callbacks and `sl_netdev_ops` for the created network devices. Module setup is controlled by `slip_maxdev`, `slip_init()`, and `slip_exit()`.

The central object is `struct slip` from `slip.h`, stored in `netdev_priv(dev)` and linked to both a `struct tty_struct` and a `struct net_device`. Important helpers include `sl_alloc_bufs()`, `sl_realloc_bufs()`, `sl_bump()`, `sl_encaps()`, `slip_transmit()`, `slip_receive_buf()`, `slip_open()`, `slip_close()`, `slip_ioctl()`, `slip_esc()`, `slip_unesc()`, and the optional `slip_esc6()`/`slip_unesc6()`.

## Control flow
Module load allocates the global `slip_devs` array, logs configured feature support, and registers `N_SLIP` with the TTY layer. When userspace attaches the line discipline to a TTY, `slip_open()` allocates or reuses a SLIP netdevice, initializes buffers and work state, binds the TTY to `struct slip`, and registers the netdevice if needed.

Receive flow starts in `slip_receive_buf()`, which filters TTY error flags and feeds bytes to the selected unescape function. `slip_unesc()` recognizes `END`, `ESC`, `ESC_END`, and `ESC_ESC`, accumulates a frame in `rbuff`, and calls `sl_bump()` at frame end. `sl_bump()` optionally decompresses CSLIP headers, builds an skb, sets protocol metadata, updates statistics, and submits the packet to the networking stack.

Transmit flow starts from `ndo_start_xmit` through `sl_xmit()`, encapsulates the skb into `xbuff` with SLIP or SLIP6 escaping, optionally compresses TCP/IP headers, and schedules `tx_work`. `slip_transmit()` writes bytes to the TTY, tracks remaining bytes with `xhead`/`xleft`, and wakes the netdev queue when transmission drains. `slip_write_wakeup()` is the TTY-side continuation hook.

Close and hangup paths detach the TTY, stop timers, cancel pending transmit work, unregister or quiesce the netdevice, and clear `SLF_INUSE`. Module unload first attempts to hang up active TTYs, then unregisters devices and unregisters the line discipline.

## Dependencies
The file depends on the TTY line-discipline API, netdevice registration and `net_device_ops`, skbuff allocation and protocol dispatch, rtnetlink serialization, workqueues, timers, module parameters, user-copy helpers, and `linux/if_slip.h` ioctl constants. Optional paths depend on `CONFIG_INET`, `CONFIG_SLIP_COMPRESSED`, `CONFIG_SLIP_MODE_SLIP6`, and `CONFIG_SLIP_SMART`.

CSLIP support depends on `<net/slhc_vj.h>` and the `slhc_*` compression helpers. SLIP6 support changes byte encoding and outfill characters. Smart keepalive/outfill support adds timers and `sl_siocdevprivate()` handling.

## Integration points
Userspace integrates through `N_SLIP` line discipline selection on a serial TTY and through netdevice configuration on the resulting `sl%d` interface. Legacy ioctls such as `SIOCGIFENCAP`, `SIOCSIFENCAP`, `SIOCSKEEPALIVE`, `SIOCSOUTFILL`, and lease operations are handled here.

The networking integration is the generated `net_device`, which supplies packet transmit, MTU change, timeout, private ioctl, open/close, and statistics behavior. The TTY integration is bidirectional: receive callbacks parse bytes into packets, while transmit work writes escaped packet bytes to `tty->ops->write()`.

## Risks
Buffer sizing is delicate because MTU changes require live reallocation while receive and transmit paths may be active. `sl_realloc_bufs()` must preserve atomicity and keep `rbuff`, `xbuff`, optional `cbuff`, and compression state consistent.

The TTY/netdev lifetime boundary is high risk. Close, hangup, module unload, write wakeups, timers, and workqueue callbacks all reference `struct slip`, so locks, `tty` NULL checks, and work cancellation must remain in the intended order.

Frame parsing is stateful. Incorrect handling of `SLF_ESCAPE`, `SLF_ERROR`, overrun conditions, or SLIP6 bit packing can silently corrupt packets or inflate drop/error counters. CSLIP adaptive mode also depends on distinguishing uncompressed, compressed, and non-IP packets correctly.

## Test/build signals
Build coverage should include plain SLIP, CSLIP with `CONFIG_INET`, SLIP6, and smart keepalive/outfill combinations. Compiler checking should validate current TTY line-discipline, netdevice, timer, and ioctl callback signatures.

Runtime signals include successful `N_SLIP` registration, attaching/detaching a TTY, `sl%d` creation, interface up/down, MTU changes, bidirectional IP traffic over escaped serial bytes, CSLIP negotiation and statistics, SLIP6 framing when enabled, transmit timeout recovery, TTY hangup cleanup, and keepalive-triggered hangup when smart mode is enabled.
