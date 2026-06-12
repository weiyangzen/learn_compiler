# Research: sources/linux/include/linux/sctp.h

## Purpose
This header defines kernel-internal wire-format structures and constants for SCTP packets, chunks, parameters, errors, and extensions. It supplements `uapi/linux/sctp.h` with protocol header layouts used by the in-kernel SCTP stack.

## Important APIs/Data Structures
Core structures include `struct sctphdr`, `struct sctp_chunkhdr`, `struct sctp_paramhdr`, `struct sctp_datahdr`, `struct sctp_idatahdr`, `struct sctp_inithdr`, `struct sctp_sackhdr`, `struct sctp_errhdr`, and many extension-specific chunks such as FWD-TSN, ADD-IP, AUTH, and stream reset structures. `enum sctp_cid` defines chunk type IDs, `enum sctp_param` defines parameter IDs in big-endian form, and `enum sctp_error` defines operation error causes. Helpers include `sctp_hdr()`, `sctp_test_T_bit()`, `SCTP_PAD4()`, and `SCTP_TRUNC4()`.

## Control Flow
Packet-processing code obtains the common SCTP header with `sctp_hdr(skb)`, then parses one or more chunks using the common chunk header length and type. Unknown chunk and parameter behavior is driven by the high-order action bits defined in the action masks. Extension chunks reuse the common layout and add protocol-specific bodies for authentication, dynamic address reconfiguration, partial reliability, ndata, and encapsulation.

## Dependencies
The header includes `linux/in.h`, `linux/in6.h`, `linux/skbuff.h`, and `uapi/linux/sctp.h`. It relies on endian-annotated integer types and `cpu_to_be16()` values for protocol constants.

## Integration Points
It is consumed by the SCTP transport implementation, netfilter helpers, LSM hooks that reference SCTP associations, and packet parsing code that works with `struct sk_buff`.

## Risks
The structures model on-the-wire layouts, so padding, endianness, and length validation are critical. Many fields are variable-length or followed by parameter arrays, making bounds checking essential in users. The action-bit masks determine interoperability behavior for unrecognized extensions.

## Test/Build Signals
Build signals come from SCTP-enabled networking configurations and users of these structure definitions. Runtime validation includes successful association setup, chunk parsing, error handling, extension negotiation, checksum handling, and fuzz or packetdrill-style malformed-packet tests.
