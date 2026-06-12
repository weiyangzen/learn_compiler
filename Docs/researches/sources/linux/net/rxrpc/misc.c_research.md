# Research: sources/linux/net/rxrpc/misc.c

## Purpose
This file defines global RxRPC tuning parameters used across receive, ACK, backlog, jumbo, and test-delay paths. It does not implement behavior directly; it supplies shared defaults that other RxRPC components read.

## Important APIs and Data Structures
The exported globals are `rxrpc_max_backlog`, `rxrpc_soft_ack_delay`, `rxrpc_idle_ack_delay`, `rxrpc_rx_window_size`, `rxrpc_rx_mtu`, and `rxrpc_rx_jumbo_max`. Under `CONFIG_AF_RXRPC_INJECT_RX_DELAY`, it also defines `rxrpc_inject_rx_delay`. These values control listen backlog limits, delayed ACK timing, idle ACK timing, receive window depth, maximum advertised receive MTU, maximum jumbo subpacket count, and optional receive delay injection.

## Control Flow
There is no local control flow beyond static initialization. Other code paths consult these globals while accepting sockets, scheduling ACKs, building ACK trailers, enforcing receive windows, advertising jumbo capability, and injecting receive delays in debug builds.

## Dependencies
The file depends on kernel and socket headers plus RxRPC internal definitions, especially `RXRPC_JUMBO()` from the protocol definitions. Consumers are spread through input, output, proc/stats, socket setup, and optional debug/test code.

## Integration Points
`rxrpc_rx_mtu` and `rxrpc_rx_jumbo_max` feed ACK trailer generation in the transmit path. `rxrpc_rx_window_size` influences call receive buffering. ACK delay values drive call event scheduling. The backlog value constrains server listen behavior. The optional injection variable integrates with debug receive-delay configuration.

## Risks
Because these are global mutable tunables, changing one can affect all network namespaces and all RxRPC sockets. MTU and jumbo defaults must stay consistent with protocol limits; advertising too much can overrun receive assumptions, while advertising too little can reduce throughput. ACK delay tuning can alter retransmission behavior and latency.

## Test and Build Signals
Build coverage is simple `CONFIG_AF_RXRPC` compilation plus optional `CONFIG_AF_RXRPC_INJECT_RX_DELAY`. Runtime validation comes from observing ACK trailer values, receive-window enforcement, backlog limits on listening sockets, jumbo-packet negotiation, delayed/idle ACK timing, and sysctl or debug paths that may expose or change these globals elsewhere.
