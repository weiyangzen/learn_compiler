# Research: sources/linux/include/net/slhc_vj.h

## Purpose
This header defines Van Jacobson TCP/IP header compression state and APIs used by SLIP-style links.

## Important APIs/data structures
- Packet type and change-bit macros describe IP, uncompressed TCP, compressed TCP, error packets, sequence/window/ack/urgent/IPID changes, special interactive/data cases, and TCP PUSH.
- `typedef byte_t` and `int32` provide legacy-sized aliases.
- `struct cstate` stores per-conversation transmit/receive compression state, saved IP/TCP headers, options, header size, and ring linkage.
- `struct slcompress` stores transmit and receive state arrays, slot limits/current ids, toss flag, and detailed compression/decompression counters.
- APIs include `slhc_init()`, `slhc_free()`, `slhc_compress()`, `slhc_uncompress()`, `slhc_remember()`, and `slhc_toss()`.

## Control flow
Transmit compression searches or updates a connection state slot, emits compressed or uncompressed TCP depending on deltas and connection id handling, and updates counters. Receive decompression restores headers from the selected receive slot; errors enter toss mode until synchronization is recovered with an uncompressed packet.

## Dependencies
The header includes Linux IP and TCP header definitions. It exposes byte-buffer APIs rather than skb-specific interfaces.

## Integration points
It integrates with serial/SLIP networking code that performs VJ compression before transmitting bytes and decompression after receiving frames. Saved header state bridges compressed packet deltas to full IP/TCP packets.

## Risks
The code is legacy and stateful: lost uncompressed synchronization can corrupt decompression until toss mode recovers. Fixed 64-byte IP/TCP option buffers must match supported option sizes. Slot limits and connection ids must be validated by implementation code.

## Test/build signals
Runtime signals include compression of normal TCP flows, uncompressed synchronization packets, compressed special cases, malformed/runt compressed packets, toss/recovery behavior, and statistics counter increments.
