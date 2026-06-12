# Research: sources/linux/include/linux/dccp.h

## Purpose
`dccp.h` provides small in-kernel helpers for parsing Datagram Congestion Control Protocol headers declared by the UAPI DCCP header.

## Important APIs/data structures
The header uses `struct dccp_hdr` and `struct dccp_hdr_ext` from `uapi/linux/dccp.h`. Helpers are `dccp_hdrx()` to locate the extended sequence header, `__dccp_basic_hdr_len()` to compute base plus extension length, `dccp_hdr_seq()` to reconstruct 24-bit or 48-bit sequence numbers, and `__dccp_hdr_len()` to include packet-type-specific header length.

## Control flow
Parsing code receives a DCCP header, checks the `dccph_x` extension bit, reconstructs sequence number and header length, then advances packet parsing using the calculated lengths.

## Dependencies
It depends on UAPI DCCP structures, byte-order helpers such as `ntohs()`/`ntohl()`, and `dccp_packet_hdr_len()` from the UAPI side.

## Integration points
The helpers integrate network stack DCCP parsing with raw packet header fields while hiding the short-versus-extended sequence-number format.

## Risks
The helpers assume the caller has already validated that the packet buffer contains the needed basic or extended header bytes. Misuse on truncated packets can read beyond valid data. Sequence reconstruction depends on correct network byte-order conversion.

## Test/build signals
Build signal is DCCP stack compilation. Runtime signals include packet parsing tests for both short and extended sequence headers and validation that computed header lengths match packet types.
