# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_transport.c

## Purpose
This file implements transport helper functions for usNIC QP groups. It manages custom RoCE port reservation and converts UDP socket file descriptors into validated socket/address information.

## Important APIs/Data Structures
Public APIs include `usnic_transport_to_str`, `usnic_transport_sock_to_str`, `usnic_transport_rsrv_port`, `usnic_transport_unrsrv_port`, `usnic_transport_get_socket`, `usnic_transport_put_socket`, `usnic_transport_sock_get_addr`, `usnic_transport_init`, and `usnic_transport_fini`. Internal state is `roce_bitmap`, `roce_next_port`, and `roce_bitmap_lock`.

## Control Flow
Initialization allocates a bitmap and reserves port 0. Custom RoCE reservation either allocates the requested port or finds the next free port and advances `roce_next_port`. Unreserve validates and clears the bit. UDP support does not reserve ports here; instead it looks up a socket fd with `sockfd_lookup`, formats or reads its IPv4 local address/port via `getname`, and releases it with `sockfd_put`.

## Dependencies
It depends on Linux bitmap, file/socket APIs, slab allocation, `net/inet_sock.h`, transport ABI definitions, and usNIC logging.

## Integration Points
`usnic_ib_qp_grp.c` uses these helpers when creating custom RoCE or IPv4 UDP flows and when deriving QP group IDs. `usnic_debugfs.c` uses formatting helpers for flow diagnostics. `usnic_ib_main.c` initializes/finalizes transport state at module load/unload.

## Risks
The bitmap size uses all `u16` port values, but automatic allocation cycles through the low 1..4096 range via `roce_next_port`. Socket lookup pins a file reference; every successful get must be paired with put. `usnic_transport_sock_get_addr` supports only AF_INET.

## Test/Build Signals
Runtime signals include successful custom RoCE QP creation with automatic and requested ports, rejection of duplicate custom ports, UDP QP creation from a bound UDP socket, and correct cleanup after QP destroy/module unload.
