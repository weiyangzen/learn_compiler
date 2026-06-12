# Research: sources/linux/include/linux/ppp_defs.h

## Purpose
Provides kernel PPP definitions, frame check sequence helper, and protocol-field validation helpers.

## Important APIs/data structures
`PPP_FCS(fcs, c)` wraps `crc_ccitt_byte()`. `ppp_proto_is_valid()` checks RFC 1661 PPP protocol-number validity for uncompressed protocol fields. `ppp_skb_is_compressed_proto()` tests whether an skb starts with a compressed PPP protocol field.

## Control flow
PPP code computes FCS byte-by-byte and validates or classifies protocol fields before dispatching packets.

## Dependencies
Includes CRC-CCITT, skbuff, and UAPI PPP definitions.

## Integration points
Used by generic PPP, PPP channel implementations, and compression/decompression paths that inspect skb protocol headers.

## Risks
`ppp_skb_is_compressed_proto()` assumes `skb->data` points to a valid PPP protocol header with enough bytes. `ppp_proto_is_valid()` assumes the protocol is not compressed.

## Test/build signals
Build PPP users. Runtime tests should cover valid/invalid protocol values, compressed protocol detection, and FCS compatibility with PPP framing.
