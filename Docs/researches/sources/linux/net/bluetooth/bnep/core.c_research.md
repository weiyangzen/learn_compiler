# Research: sources/linux/net/bluetooth/bnep/core.c

## Purpose
`core.c` implements BNEP session management, BNEP control message handling, RX/TX frame translation, module initialization, and the kernel-facing connection management functions used by BNEP socket ioctls.

## Important APIs/data structures
The external functions are `bnep_add_connection()`, `bnep_del_connection()`, `bnep_get_connlist()`, and `bnep_get_conninfo()`. Important local state includes `bnep_session_list`, `bnep_session_sem`, module parameters `compress_src` and `compress_dst`, and per-session `struct bnep_session`.

## Control flow
`bnep_add_connection()` validates an L2CAP socket, allocates an Ethernet netdevice with `bnep_session` private data, initializes swapped local/remote Ethernet addresses, sets optional default filters, registers the netdev, links the session, and starts a `kbnepd` thread. The session thread drains the L2CAP receive queue into `bnep_rx_frame()`, drains the write queue into `bnep_tx_frame()`, wakes netdev queues, and on termination unregisters the netdev, marks socket error, drops the file reference, unlinks the session, and frees the netdev. RX control packets update protocol or multicast filters or respond to setup requests. RX data packets decompress BNEP headers into Ethernet frames and submit them through `netif_rx()`. TX packets optionally compress source/destination Ethernet addresses and send via `kernel_sendmsg()`.

## Dependencies
It depends on module, kthread, file, Ethernet, unaligned access, Bluetooth, L2CAP, and HCI core helpers. It calls functions declared in `bnep.h` and implemented in `sock.c` and `netdev.c`.

## Integration points
`sock.c` calls its connection-management APIs from ioctls. `netdev.c` queues skbs to the session socket's write queue, which the session thread sends. The Bluetooth core autoloads the module through `MODULE_ALIAS("bt-proto-4")`.

## Risks
Frame parsing is length-sensitive, especially extension headers and control message lengths. Session lifetime crosses netdevice, socket file, kthread, and module references. Filter behavior depends on compile-time symbols. Header compression modifies skbs by pulling Ethernet addresses, so only linearized skb data is currently supported.

## Test/build signals
Useful signals include successful module init, BNEP socket init, `bnep%d` netdev registration, RX/TX counters increasing, correct responses to filter setup messages, duplicate-session rejection with `-EEXIST`, and clean teardown after `BNEPCONNDEL`.
