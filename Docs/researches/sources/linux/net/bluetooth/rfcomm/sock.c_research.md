# Research: sources/linux/net/bluetooth/rfcomm/sock.c

## Purpose
`rfcomm/sock.c` implements the PF_BLUETOOTH/BTPROTO_RFCOMM socket interface on top of RFCOMM DLCs.

## Important APIs/Data Structures
- `rfcomm_proto` defines socket private storage as `struct rfcomm_pinfo`.
- `rfcomm_sock_ops` implements release, bind, connect, listen, accept, getname, sendmsg, recvmsg, shutdown, setsockopt, getsockopt, ioctl, poll, timestamp, and compat ioctl support.
- `rfcomm_sk_list` tracks all RFCOMM sockets under a read/write lock.
- DLC callbacks `rfcomm_sk_data_ready()` and `rfcomm_sk_state_change()` bridge core DLC events into socket receive queues, accept queues, and socket state changes.
- `rfcomm_connect_ind()` is exported to the core to create accepted child sockets for incoming DLCs.

## Control Flow
Socket creation allocates a DLC, attaches socket callbacks, sizes buffers, and links the socket globally. Bind records source address/channel and prevents duplicate listeners. Connect sets destination/channel, drops the socket lock before calling `rfcomm_dlc_open()`, then waits for `BT_CONNECTED`. Listen chooses an unused channel if none was bound and marks the socket `BT_LISTEN`. Accept waits on the parent accept queue populated by `rfcomm_connect_ind()`. Send path waits for readiness, builds MTU-sized skb fragments, and queues them to the DLC. Receive path accepts deferred setup on first read when needed, otherwise drains the Bluetooth stream receive queue and unthrottles once memory pressure falls.

## Dependencies
The file depends on Bluetooth socket helpers, RFCOMM core APIs, L2CAP connection info for `RFCOMM_CONNINFO`, debugfs, procfs, compat ioctl helpers, and optional `CONFIG_BT_RFCOMM_TTY` ioctl forwarding.

## Integration Points
Registered through `rfcomm_init_sockets()` as BTPROTO_RFCOMM. The core protocol calls `rfcomm_connect_ind()` for inbound DLC setup. Optional TTY support is reached via `rfcomm_dev_ioctl()` when generic Bluetooth socket ioctl handling does not consume a command. Procfs/debugfs expose socket state.

## Risks
Close/destruct paths must coordinate socket ownership of the DLC with core callbacks and accepted child sockets. The state-change callback deliberately drops the DLC lock around `rfcomm_sock_kill()` to avoid destructor deadlock. Memory accounting in `rfcomm_sk_data_ready()` and recv unthrottle must stay balanced. This snapshot includes duplicated code in `rfcomm_sock_bind()` and `rfcomm_sock_getsockopt_old()`, which appears likely to fail compilation or at least deserves review.

## Test/Build Signals
Build signals include RFCOMM with and without `CONFIG_BT_RFCOMM_TTY`, plus `CONFIG_COMPAT`. Runtime tests should cover bind/listen/accept, automatic channel allocation, outbound connect timeout, deferred setup, socket option round trips, ioctl fallback behavior, send/receive memory throttling, procfs/debugfs output, and release while DLC callbacks are active.
