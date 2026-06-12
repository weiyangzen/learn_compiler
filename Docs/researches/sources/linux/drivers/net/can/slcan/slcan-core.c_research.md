# Research: sources/linux/drivers/net/can/slcan/slcan-core.c

## Purpose
This file implements the `N_SLCAN` TTY line discipline and SocketCAN netdevice bridge for ASCII SLCAN protocol adapters. It converts between CAN frames and serial commands, handles adapter state/error messages, and exposes a CAN netdevice per attached TTY.

## Important APIs/data structures
`struct slcan` embeds `struct can_priv`, TTY/netdev pointers, RX/TX ASCII buffers, write-progress state, a TX work item, flags, command flags, and a wait queue for synchronous adapter commands. Public helpers for ethtool are `slcan_err_rst_on_open()` and `slcan_enable_err_rst_on_open()`. Runtime entry points are `slcan_ldisc` callbacks and `slcan_netdev_ops`.

## Control flow
Line discipline open requires `CAP_NET_ADMIN`, allocates a CAN netdevice, initializes buffers/workqueue state, attaches to the TTY, and registers the CAN device. TTY receive bytes are framed by CR or BEL in `slcan_unesc()` and dispatched to frame, error, or state decoders. Netdev TX stops the queue, ASCII-encodes the CAN frame, writes to the TTY, and relies on write wakeups plus `slcan_transmit()` to flush remaining bytes and wake the queue. Netdev open may send close, bitrate, error-reset, listen-only, or open commands before starting the queue.

## Dependencies
It depends on TTY line discipline APIs, workqueues, rtnetlink/netdevice APIs, SocketCAN skb and dev helpers, hex helpers, user-copy for `SIOCGIFNAME`, and `slcan.h`.

## Integration points
Userspace activates this path by setting the TTY line discipline to `N_SLCAN`. The CAN framework calls the netdev operations, while ethtool uses helpers exposed through `slcan-ethtool.c`. Adapter commands such as `S`, `O`, `L`, `C`, and `F` are sent through the same TTY write machinery used for frames.

## Risks
TTY callbacks may run concurrently, so buffer and command state rely on `sl->lock`, work flushing, and `SLF_XCMD` wait semantics. The parser mutates `rbuff` to terminate ID/counter strings; malformed or truncated messages increment errors or are ignored. Command waits can time out if the TTY driver never calls write wakeup. Close must flush work before freeing the netdevice.

## Test/build signals
Build requires `CONFIG_CAN_SLCAN` and TTY line discipline support. Runtime tests should attach slcan to a PTY or serial adapter, verify `SIOCGIFNAME`, open/close with and without bitrate, transmit/receive standard and extended frames, parse `e` and `s` status messages, and toggle the ethtool private flag.
