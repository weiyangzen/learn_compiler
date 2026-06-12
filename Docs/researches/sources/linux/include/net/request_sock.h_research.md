# Research: sources/linux/include/net/request_sock.h

## Purpose
Defines the mini-socket representation for pending connection requests, request-socket operations, SYN preservation, Fast Open queue state, and accept queue helpers.

## Important APIs/Data Structures
`struct request_sock_ops`, `struct saved_syn`, `struct request_sock`, `struct fastopen_queue`, `struct request_sock_queue`, `skb_steal_sock`, `reqsk_put/free`, queue add/remove/count helpers, and `tcp_synack_window`.

Source inventory: 13 structs, 1 enums, 0 callback typedefs, 5 macros, and 16 function declarations or inline helpers. Representative structs: `request_sock`, `sk_buff`, `dst_entry`, `proto`, `request_sock_ops`, `kmem_cache`, `saved_syn`, `sock_common`, plus 5 more. Representative enums: `sk_rst_reason`. Representative macros: `rsk_refcnt`, `rsk_hash`, `rsk_listener`, `rsk_window_clamp`, `rsk_rcv_wnd`. Representative functions/helpers: `inet_reqsk`, `req_to_sk`, `skb_steal_sock`, `reqsk_free`, `reqsk_put`, `reqsk_fastopen_remove`, `reqsk_queue_empty`, `READ_ONCE`, `reqsk_queue_remove`, `reqsk_queue_removed`, plus 6 more.

## Control Flow
Listen paths allocate request sockets for incoming connection attempts, attach timers and protocol ops, place established children on the accept queue, steal prefetched sockets from SKBs when needed, and release requests by refcount.

## Dependencies
The header includes `<linux/slab.h>`, `<linux/spinlock.h>`, `<linux/types.h>`, `<linux/bug.h>`, `<linux/refcount.h>`, `<net/sock.h>`, `<net/rstreason.h>`. Its include guard is `_REQUEST_SOCK_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#if `.

## Integration Points
Used by TCP and other connection-oriented protocols, SYN cookie/Fast Open handling, accept queues, socket memory lifetime, and reset reason reporting.

## Risks
The header casts `request_sock` to `sock`, manipulates SKB socket ownership, and has syncookie-specific paths. Refcount, listener ownership, and accept queue locking are critical.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/request_sock.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
