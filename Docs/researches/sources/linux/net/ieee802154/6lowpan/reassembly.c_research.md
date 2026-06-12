# Research: sources/linux/net/ieee802154/6lowpan/reassembly.c

## Purpose

`reassembly.c` implements 6LoWPAN fragment queueing and reassembly for IEEE 802.15.4. It parses FRAG1/FRAGN headers, keys fragment queues by datagram metadata and IEEE 802.15.4 addresses, uses the kernel `inet_frags` infrastructure, exposes per-netns fragment sysctls, and returns completed IPv6 packets to the lowpan receive path.

## Important APIs and Data Structures

- Core entry points are `lowpan_frag_rcv()`, `lowpan_net_frag_init()`, and `lowpan_net_frag_exit()`.
- Fragment infrastructure uses `lowpan_frags`, `lowpan_frags_ops`, `lowpan_rhash_params`, and cache name `lowpan-frags`.
- Queue helpers include `lowpan_frag_init()`, `lowpan_frag_expire()`, `fq_find()`, `lowpan_frag_queue()`, and `lowpan_frag_reasm()`.
- Header parsing uses `lowpan_get_cb()` and `struct lowpan_802154_cb`.
- Reassembled-packet dispatch uses `lowpan_invoke_frag_rx_handlers()`, `lowpan_frag_rx_h_iphc()`, and `lowpan_rx_h_ipv6()`.

## Control Flow

`lowpan_frag_rcv()` peeks IEEE 802.15.4 source/destination addresses, parses the fragment datagram size, tag, and optional offset, and for FRAG1 immediately decompresses IPHC or strips the IPv6 dispatch before queueing. It rejects oversized datagrams above `IPV6_MIN_MTU`, then finds or creates an inet fragment queue by tag, size, source, and destination.

`lowpan_frag_queue()` checks for completed queues, computes byte offsets, validates final-length consistency, inserts the skb into the fragment tree, updates queue accounting, marks first/last fragments, and calls `lowpan_frag_reasm()` when all bytes have arrived. Per-netns setup creates the fragment directory and optional sysctls for thresholds and timeout.

## Dependencies

The file depends on IEEE 802.15.4 address parsing, generic 6LoWPAN helpers, IPv6 fragment constants, inet fragment queues, rhashtable hashing, sysctl support, per-net operations, skb ownership APIs, and private RX helpers from `6lowpan_i.h`.

## Integration Points

`rx.c` calls `lowpan_frag_rcv()` when it sees FRAG1 or FRAGN dispatch bytes. `core.c` calls `lowpan_net_frag_init()` during module load and `lowpan_net_frag_exit()` during unload. Reassembly reinvokes lowpan RX handlers so completed datagrams are delivered as IPv6 packets through the lowpan netdevice.

## Risks

Fragment offset/length validation is critical; incorrect `INET_FRAG_LAST_IN` or `meat/len` handling can accept corrupt datagrams or leak queued memory. Queue keys must exactly match the sender/receiver address tuple and datagram tag, or fragments will never combine. The code relies on skb `cb` size compatibility with inet fragment control blocks. Sysctl table duplication for non-init netns must be freed on unregister.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_SYSCTL`, registration of pernet fragment operations, and no `BUILD_BUG_ON` failures for skb control-block sizing. Runtime signals include successful FRAG1/FRAGN reassembly, rejection of oversized or malformed fragments, fragment timeout cleanup, functioning `/proc/sys/net/ieee802154/6lowpan/*` controls when sysctl is enabled, and no fragment memory leaks under packet loss.
