# Research: sources/linux/net/netfilter/nf_conntrack_h323_asn1.c

## Purpose
`nf_conntrack_h323_asn1.c` is a BER/PER-style decoder library for the H.323 conntrack/NAT helper. It decodes selected H.323, RAS, Q.931, and multimedia control structures into generated C structs so the helper can find embedded addresses, ports, and message fields.

## Important APIs/Data Structures
`struct field_t` describes generated ASN.1 fields: type, size encoding, lower/upper bounds, attributes, destination offset, and child field table. `struct bitstr` tracks the input buffer, current byte, end pointer, and bit offset. `Decoders[]` maps type IDs to functions such as `decode_seq()`, `decode_choice()`, `decode_octstr()`, and `decode_seqof()`.

Public decoders are `DecodeRasMessage()`, `DecodeMultimediaSystemControlMessage()`, and `DecodeQ931()`. `DecodeH323_UserInformation()` is internal and used from Q.931 User-User IE parsing. The generated field tables come from the included `nf_conntrack_h323_types.c`.

## Control Flow
Low-level helpers read PER length encodings, individual bits, bitmaps, and aligned integers while checking that the requested bytes/bits remain within the input. Primitive decoders skip or capture fields depending on the `DECODE` attribute. `decode_seq()` reads extension and optional-field bitmaps, decodes root fields, then optionally decodes extension fields. `decode_seqof()` reads an item count, stores an effective capped count, and decodes repeated child entries. `decode_choice()` reads a selected alternative, handles extensions/open types, and dispatches to the child decoder.

`DecodeQ931()` first parses the Q.931 envelope: protocol discriminator, call reference, message type, and information elements. When it finds a User-User IE, it calls `DecodeH323_UserInformation()` on the embedded H.323 payload.

## Dependencies
The file depends on `linux/netfilter/nf_conntrack_h323_asn1.h` for decoded structure definitions and error codes, and on the generated `nf_conntrack_h323_types.c` field metadata. Optional tracing uses `printk` in-kernel or `printf` outside the kernel.

## Integration Points
The H.323 conntrack/NAT helper calls these decoders to interpret signaling payloads and locate fields needed for expectations or NAT rewriting. The decoder writes offsets or decoded values into caller-provided H.323 structs according to generated offsets.

## Risks
Boundary checking is the core safety property because inputs are network-controlled. Bit alignment, extension bitmap lengths, open-type lengths, and count capping must remain correct to avoid overreads or corrupt decoded output. Generated field offsets must match the target structs. The provided source snapshot includes duplicated increments and an extra brace-like artifact in some decoder bodies, which are strong build/review signals for this subset.

## Test/Build Signals
Build signals include successful inclusion of generated H.323 type tables and no compiler errors in decoder control flow. Runtime tests should include valid and truncated RAS, Q.931, and multimedia control messages; extension choices; open fields; oversized `SEQOF` counts; absent User-User IE; boundary failures; and decoded address/TTL fields used by the helper.
