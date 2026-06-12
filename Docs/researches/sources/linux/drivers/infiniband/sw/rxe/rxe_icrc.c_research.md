# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_icrc.c

## Purpose
`rxe_icrc.c` computes, generates, and verifies the RoCE invariant CRC for RXE packets.

## Important APIs/Data Structures
Public functions are `rxe_icrc_check` and `rxe_icrc_generate`. Local helpers are `rxe_crc32` and `rxe_icrc_hdr`. Important data structures include `struct sk_buff`, IPv4/IPv6 headers, UDP header, RXE BTH, and `struct rxe_pkt_info`.

## Control Flow
Header CRC computation starts from the masked LRH seed, copies IP/UDP headers into a pseudo-header buffer, masks invariant IPv4 or IPv6 fields and UDP checksum, appends BTH with reserved QPN bits masked, then CRCs the remaining transport headers. Check computes header CRC, extends it over payload plus BTH pad bytes, complements it, and compares with the packet ICRC at the end of `paylen`. Generate follows the same computation and writes the complemented ICRC to the packet.

## Dependencies
The file depends on Linux `crc32_le`, skbuff/IP/IPv6/UDP header helpers, RXE header accessors (`payload_addr`, `payload_size`, `bth_pad`), and opcode header lengths.

## Integration Points
RXE send paths call generation before transmitting packets; receive paths call check before accepting packets. It relies on `pkt->hdr`, `pkt->paylen`, and `skb->protocol` being initialized by packet construction/parsing.

## Risks
Incorrect invariant masking causes interoperability failures. Packet length assumptions are critical because the ICRC pointer is derived from `pkt->hdr + pkt->paylen - RXE_ICRC_SIZE`. IPv4 and IPv6 pseudo-header handling must stay in sync with RoCEv2 requirements.

## Test/Build Signals
Signals include interop with hardware/software RoCE peers, packet captures with valid ICRC, injected ICRC mismatch rejection, IPv4 and IPv6 traffic, and zero/nonzero pad cases.
