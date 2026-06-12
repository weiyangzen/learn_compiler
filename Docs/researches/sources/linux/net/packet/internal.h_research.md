# Research: sources/linux/net/packet/internal.h

## Purpose

`internal.h` defines private AF_PACKET data structures shared by `af_packet.c` and `diag.c`. It captures packet socket state, TPACKET ring layout, fanout metadata, rollover counters, multicast memberships, and flag helpers.

## Important APIs and Data Structures

`struct packet_sock` embeds `struct sock` first and adds fanout, stats, RX/TX rings, bind and mmap locks, protocol binding, cached device, multicast list, TPACKET version/header settings, flags, completion, and drop counters. `struct packet_ring_buffer` describes mmap ring backing pages, frame geometry, ownership accounting, and either V1/V2 ownership maps or V3 block descriptor state. `struct tpacket_kbdq_core` is the V3 kernel block descriptor queue. `struct packet_fanout` stores net namespace, group ID/type/flags, BPF or round-robin data, member sockets, and the shared packet hook. `packet_sock_flag_set()` and `packet_sock_flag()` are the common bit helpers.

## Control Flow

This header has no executable control flow beyond inline flag access. Its structures drive the lifecycle implemented in `af_packet.c`: sockets are allocated as `packet_sock`, rings are allocated and mmapped through `packet_ring_buffer`, fanout groups replace individual packet hooks with a shared hook, and diagnostics read the same state through `diag.c`.

## Dependencies

The header requires kernel refcounts, socket/skbuff-visible types, netdevice constants such as `MAX_ADDR_LEN`, packet socket ABI types such as `enum tpacket_versions`, BPF program pointers, and RCU annotations. It declares the global `fanout_mutex` exported by `af_packet.c`.

## Integration Points

`diag.c` uses these structures to report packet sockets, rings, multicast lists, and fanout state. `af_packet.c` uses them for all AF_PACKET operation. The layout is also indirectly coupled to userspace TPACKET ABI expectations because ring fields encode frame/block ownership and status visible through mmap.

## Risks

Changing these structures has broad blast radius. `struct packet_sock` must keep `struct sock` first for `pkt_sk()`. Ring fields are concurrently touched by softirq receive, process-context socket operations, mmap VM callbacks, and userspace through shared pages, so alignment and ownership semantics matter. `packet_fanout::arr[]` is RCU-protected and sized by `max_num_members`; misuse can cause stale socket access. Flag additions must stay synchronized with socket options and diagnostic output.

## Test and Build Signals

Build signals come from compiling both AF_PACKET implementation and diagnostics. Runtime signals include stable packet socket creation/destruction, ring setup for all TPACKET versions, fanout join/leave, SOCK_DIAG dumps, and clean lockdep/KCSAN behavior around ring and fanout access.
