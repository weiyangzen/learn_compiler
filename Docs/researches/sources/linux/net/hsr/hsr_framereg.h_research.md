# Research: sources/linux/net/hsr/hsr_framereg.h

## Purpose
Defines HSR/PRP frame registry structures and declares node database, duplicate-discard, supervision, address-substitution, pruning, and query APIs.

## Important APIs/Data Structures
- `struct hsr_frame_info` stores skb variants, ingress port, source node, sequence number, and classification flags.
- `struct hsr_node` stores MAC A/B identities, receive timestamps, SAN flags, duplicate sequence xarray/buffer, port count, and RCU head.
- `struct hsr_seq_block` stores one block of duplicate-detection bits for one or more ports.
- Sequence macros define 128-bit blocks and 64 maximum active blocks.

## Control Flow
The header has no executable flow aside from inline `hsr_seq_block_size()`, which computes a node's sequence-block allocation size and warns if `seq_port_cnt` is zero.

## Dependencies
- `hsr_main.h` for protocol constants, port types, and private structures.
- Xarray, list, bitmap, RCU, and skb types from included kernel headers through `hsr_main.h`.
- KUnit conditional declaration of `hsr_get_seq_block()`.

## Integration Points
- Used by `hsr_forward.c`, `hsr_device.c`, `hsr_debugfs.c`, and `hsr_main.c`.
- Exposes APIs consumed by HSR netlink and slave receive code outside this listed subset.

## Risks
- `struct hsr_seq_block` uses a flexible-array-like two-dimensional bitmap; allocation must always use `hsr_seq_block_size()`.
- Port count differs between PRP and HSR, so duplicate-discard callers must use protocol-appropriate port indexes.
- `hsr_frame_info` owns multiple skb pointers; forwarding cleanup must free only the variants it owns.

## Test/Build Signals
- KUnit builds can call `hsr_get_seq_block()` when `CONFIG_KUNIT` is enabled.
- Compile-time integration with frame registry and forwarding implementation is the main signal.
