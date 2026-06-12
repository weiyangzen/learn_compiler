# Research: sources/linux/net/xdp/xsk.c

## Purpose

`xsk.c` is the AF_XDP socket core. It registers PF_XDP, manages socket lifecycle, bind and ring setup, RX redirect delivery, TX wakeup and generic transmit, mmap offsets, stats/options, netdevice teardown, and per-network socket lists.

## Important APIs/Data Structures

- `xsk_proto_ops` implements PF_XDP release, bind, poll, setsockopt, getsockopt, sendmsg, recvmsg, and mmap.
- `xsk_create()` initializes `struct xdp_sock` state and per-net list membership.
- `xsk_bind()` attaches a socket to a netdevice queue and UMEM/pool.
- Exported driver helpers include wakeup flag setters, `xsk_get_pool_from_qid()`, `xsk_reg_pool_at_qid()`, `xsk_clear_pool_at_qid()`, `xsk_tx_completed()`, `xsk_tx_release()`, and TX descriptor peek helpers.
- Redirect helpers `__xsk_map_redirect()` and `__xsk_map_flush()` deliver XDP frames to sockets.

## Control Flow

Socket setup proceeds through ring setsockopts, UMEM registration, mmap of rings, and `bind()`. Bind validates flags, queue IDs, shared-UMEM rules, creates or references an `xsk_buff_pool`, assigns it to the netdevice queue, records device/queue state, and marks the socket bound with memory barriers. RX redirect validates bound state and queue identity, copies or zero-copy posts descriptors to the RX ring, and flushes the producer pointer later. TX send/poll either calls driver wakeup for zero-copy mode or drains TX descriptors through generic SKB transmit in copy mode. Release removes map entries, unbinds the device, destroys unowned queues, orphans the socket, and drops references.

## Dependencies

The file depends on socket core, BPF/XDP redirect context, netdevice queue and lease APIs, busy-poll support, AF_XDP ring helpers, UMEM creation, buffer-pool assignment, sk_buff transmit, netdevice notifier infrastructure, pernet operations, and XSKMAP cleanup hooks.

## Integration Points

Drivers interact through exported pool lookup, wakeup flags, TX completion and descriptor APIs. XDP programs redirect into sockets through XSKMAP and `__xsk_map_redirect()`. User space interacts via PF_XDP sockets, `SOL_XDP` options, ring mmap offsets, poll, sendmsg/recvmsg wakeups, and statistics/options getsockopts.

## Risks

The code relies on memory barriers for state and queue publication. Shared UMEM has strict rules about queue ownership and fill/completion rings. Generic TX has complex completion queue backpressure and multi-buffer SKB cleanup. Netdevice unregister must unbind sockets and clear pool device references without racing drivers or maps.

## Test/Build Signals

Tests should cover PF_XDP creation requiring `CAP_NET_RAW`, ring setup with power-of-two entries, UMEM registration, bind modes (`COPY`, `ZEROCOPY`, shared UMEM, need-wakeup, SG), mmap offsets, poll/send/recv wakeups, XSKMAP redirect RX, generic TX completions, netdevice unregister, and stats/options getsockopts.
