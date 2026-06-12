# Research: sources/linux/include/linux/nvme-tcp.h

## Purpose
`nvme-tcp.h` defines NVMe over TCP protocol constants and PDU wire structures. It covers discovery/admin defaults, digest and data constraints, protocol format versions, TLS ciphers, fatal termination status codes, PDU types, flags, and the union of all TCP PDU layouts.

## Important APIs/Data Structures
- Constants include `NVME_TCP_DISC_PORT`, `NVME_TCP_ADMIN_CCSZ`, `NVME_TCP_DIGEST_LENGTH`, and minimum/maximum data or termination lengths.
- Enums define protocol format version, TLS cipher IDs, fatal error statuses, digest options, PDU types, and PDU flags.
- `struct nvme_tcp_hdr` is the common PDU prefix.
- Specific PDU structures cover ICReq, ICResp, TermReq, capsule command, capsule response, R2T, and data PDUs.
- `union nvme_tcp_pdu` overlays all PDU variants for parsing and dispatch.

## Control Flow
NVMe/TCP peers exchange ICReq/ICResp during connection initialization, negotiate digest and data settings, then send command capsules, responses, R2T prompts, and data PDUs. Fatal errors are reported with termination PDUs carrying status and offending header/data context.

## Dependencies
The header depends on NVMe command/completion structures from `nvme.h`, size constants such as `SZ_8K`, and standard kernel integer/endian types. TLS cipher IDs integrate with kernel TLS support in transport code.

## Integration Points
NVMe TCP host and target transports parse socket byte streams into these PDU structures. Discovery services use port 8009, while normal fabrics connections use negotiated transport addresses from NVMe discovery records.

## Risks
PDU layout, `hlen`, `pdo`, `plen`, and digest fields must be validated before use to avoid malformed-packet handling bugs. Digest flags require matching CRC calculation and placement. TLS cipher negotiation must reject unsupported or mismatched ciphers.

## Test/Build Signals
Protocol tests should cover IC negotiation, command/response capsules, R2T/data transfer, header and data digests, TLS cipher selection, malformed PDU termination, and min/max PDU length boundaries. Interop with independent NVMe/TCP implementations is a key signal.
