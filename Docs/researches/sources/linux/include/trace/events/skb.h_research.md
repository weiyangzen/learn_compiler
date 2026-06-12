# Research: sources/linux/include/trace/events/skb.h

## Purpose
This header defines SKB lifecycle and data-copy tracepoints. It focuses on packet frees, packet consumption, and `skb_copy_datagram_iovec` copies, with drop-reason reporting for packet loss diagnosis.

## Important APIs/data structures
Generated APIs include `trace_kfree_skb()`, `trace_consume_skb()`, and `trace_skb_copy_datagram_iovec()`. The file expands `DEFINE_DROP_REASON()` to export `SKB_DROP_REASON_*` enum values and to build symbolic printing for `enum skb_drop_reason`. `kfree_skb` records SKB address, freeing location, receive socket, protocol, and drop reason. `consume_skb` records SKB address and location. The copy event records SKB address and copy length.

## Control flow
Networking code calls `kfree_skb` when an SKB is freed as a drop, `consume_skb` when it is normally consumed, and the datagram copy tracepoint during SKB-to-iovec copy operations. The tracepoint snapshots pointer values, protocol, reason, and length at the call site.

## Dependencies
The header includes `<linux/skbuff.h>`, `<linux/netdevice.h>`, and `<linux/tracepoint.h>`. It depends on `DEFINE_DROP_REASON`, `enum skb_drop_reason`, `ntohs()`, and SKB protocol layout.

## Integration points
These events integrate with the networking stack, drop monitor tooling, ftrace/perf/BPF, and packet-loss diagnosis workflows. `kfree_skb` is especially important because it provides both a symbolic drop reason and a call-site symbol through `%pS`.

## Risks
These are high-frequency events on busy systems. Pointer fields and call-site symbols can reveal kernel layout information depending on permissions and symbol settings. Drop-reason mappings must remain synchronized with the SKB drop-reason enum machinery.

## Test/build signals
Build signals include successful expansion of all drop-reason enum definitions and trace events. Runtime signals include populated `skb:kfree_skb` events with symbolic reasons, `consume_skb` records for normal packet consumption, and copy length records when datagram copy paths are exercised.
