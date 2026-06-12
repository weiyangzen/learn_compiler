# Research: sources/linux/drivers/net/slip/slhc.c

## Purpose
`slhc.c` provides Van Jacobson TCP/IP header compression and decompression helpers for low-speed serial links such as CSLIP. It maintains transmit and receive connection-state slots, compresses eligible IPv4/TCP ACK packets into compact deltas, restores compressed packets on receive, and exports the helper API for SLIP users.

## Important APIs/Data Structures
- `struct slcompress` stores transmit/receive state arrays, slot limits, current/oldest slot indices, flags, and statistics.
- `struct cstate` entries store saved IP/TCP headers, options, slot ids, linked-list order, and initialization state.
- Exported APIs are `slhc_init()`, `slhc_free()`, `slhc_remember()`, `slhc_compress()`, `slhc_uncompress()`, and `slhc_toss()`.
- Helpers `encode()`, `decode()`, `put16()`, and `pull16()` implement compact delta encoding with bounds checks.

## Control Flow
`slhc_init()` validates slot counts, allocates compression state, initializes transmit LRU order, and starts receive state in toss mode until an explicit connection id arrives. `slhc_compress()` rejects non-IPv4, non-TCP, fragmented, control, or malformed packets as uncompressed. For eligible TCP ACK packets, it finds or reuses a transmit state, verifies invariant IP/TCP fields and options, encodes changed sequence/ack/window/urgent/IP-id fields, handles special interactive/data-transfer cases, and emits compressed or uncompressed TCP with a slot id. `slhc_remember()` accepts uncompressed TCP packets, verifies IP checksum and slot index, and seeds receive state. `slhc_uncompress()` decodes compressed deltas against the current receive state, reconstructs IP/TCP headers and options, recalculates the IP checksum, and returns the restored packet length. `slhc_toss()` marks receive state invalid after errors.

## Dependencies
Full behavior is compiled under `CONFIG_INET` and depends on IPv4, TCP header definitions, checksumming, unaligned access helpers, and exported SLHC structures from `net/slhc_vj.h`. Without `CONFIG_INET`, exported stubs log debug messages and fail.

## Integration Points
The SLIP driver uses these exported symbols for CSLIP compressed header mode. Packet type markers such as `SL_TYPE_COMPRESSED_TCP` and `SL_TYPE_UNCOMPRESSED_TCP` are set in the first byte of emitted packets according to the SLHC protocol expectations.

## Risks
Compression operates on caller-provided packet buffers and assumes enough output space in `ocp`. Correctness depends on strict bounds checks before reading variable IP/TCP header sizes and compressed delta fields. Receive state is fragile after line errors; implicit connection-id packets are dropped until a valid explicit state arrives. Header copies preserve only expected options, so unsupported header changes force uncompressed packets.

## Test/Build Signals
Build signals include `CONFIG_SLHC` and useful runtime implementation only with `CONFIG_INET`. Runtime tests should cover allocation with valid/invalid slot counts, uncompressed seeding through `slhc_remember()`, compressed round trips for normal TCP ACK/data cases, toss behavior after malformed packets, and fallback stubs on non-INET builds.
