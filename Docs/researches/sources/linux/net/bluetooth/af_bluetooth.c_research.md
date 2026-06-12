# Research: sources/linux/net/bluetooth/af_bluetooth.c

## Purpose
`af_bluetooth.c` implements the PF_BLUETOOTH address-family core: protocol registration, socket allocation helpers, accept queues, common recv/poll/ioctl helpers, procfs socket listing, debugfs root setup, and Bluetooth core module initialization.

## Important APIs/data structures
Important exported APIs include `bt_sock_register()`, `bt_sock_unregister()`, `bt_sock_alloc()`, `bt_sock_link()`, `bt_sock_unlink()`, `bt_sock_linked()`, `bt_accept_enqueue()`, `bt_accept_unlink()`, `bt_accept_dequeue()`, `bt_sock_recvmsg()`, `bt_sock_stream_recvmsg()`, `bt_sock_poll()`, `bt_sock_ioctl()`, `bt_sock_wait_state()`, `bt_sock_wait_ready()`, `bt_procfs_init()`, and `bt_procfs_cleanup()`. It owns the `bt_proto[]` protocol table and exported `bt_debugfs`.

## Control flow
Socket creation validates `init_net`, protocol range, requests `bt-proto-%d` if needed, then calls the registered protocol's `create()` operation under the protocol lock. Socket helpers allocate Bluetooth sockets, link them into per-protocol lists, manage accept queues, and provide common datagram/stream receive logic. Module init runs selftests, creates the Bluetooth debugfs root, initializes LEDs and sysfs, registers PF_BLUETOOTH, then initializes HCI sockets, L2CAP, SCO, and management in order. Failure paths unwind in reverse. Exit tears down ISO, management, SCO, L2CAP, HCI sockets, PF_BLUETOOTH, sysfs, LEDs, and debugfs.

## Dependencies
It depends on kernel socket, procfs, debugfs, ethtool, polling, skb, and module infrastructure. Within this subset, BNEP uses `bt_sock_register()`, `bt_sock_alloc()`, procfs helpers, and the `bt-proto-4` autoload path.

## Integration points
Every Bluetooth protocol module registers through this file. BNEP's `sock.c` registers `BTPROTO_BNEP`; 6LoWPAN uses the exported `bt_debugfs` root; HCI device code outside this subset supplies sysfs, management, HCI sockets, and timestamp info.

## Risks
Protocol registration is global and protected by `bt_proto_lock`; missing module reference handling could race unload against socket create. Accept queue operations are explicitly designed to avoid child socket freeing while dequeued. Initialization ordering is important because optional modules assume PF_BLUETOOTH and debugfs/sysfs infrastructure exist.

## Test/build signals
Build should export symbols needed by protocol modules. Runtime signals include PF_BLUETOOTH socket creation, `request_module("bt-proto-%d")` autoload, `/proc/net` entries via `bt_procfs_init()`, and clean init unwind when lower-layer initialization fails.
