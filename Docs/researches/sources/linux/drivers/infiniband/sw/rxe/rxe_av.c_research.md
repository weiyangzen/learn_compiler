# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_av.c

## Purpose
`rxe_av.c` implements address-vector conversion, validation, and lookup for RXE packet transmission.

## Important APIs/Data Structures
Key functions are `rxe_init_av`, `rxe_av_chk_attr`, `rxe_ah_chk_attr`, `rxe_av_from_attr`, `rxe_av_to_attr`, `rxe_av_fill_ip_info`, and `rxe_get_av`. Important structures include `struct rxe_av`, `struct rdma_ah_attr`, `struct ib_global_route`, `struct rxe_qp`, `struct rxe_ah`, and `struct rxe_pkt_info`.

## Control Flow
Validation checks GRH attributes when present, including sgid index bounds and network type constrained to IPv4 or IPv6. Conversion from RDMA AH attributes copies DGID, flow label, sgid index, hop limit, traffic class, and port number into RXE AVs; conversion back sets RoCE AH type and GRH fields. IP info filling converts source and destination GIDs to socket addresses and records RXE network type. Packet AV lookup returns the primary AV for RC/UC, resolves AH pool entries for newer UD paths using `ah_num`, or falls back to embedded old-provider UD AVs.

## Dependencies
The file depends on RDMA AH/GID helpers, RXE object pools, RXE QP/AH/packet definitions, and network type constants.

## Integration Points
Requester/sender paths use AVs to build network packets. AH verbs create objects that hold `struct rxe_av`. UD send paths may reference AH pool indexes or embedded AVs depending on provider ABI behavior.

## Risks
AV validation trusts `grh->sgid_attr` to be present and meaningful for GRH attributes. Pool lookup paths must drop AH refs when not returning them. Incorrect network type or GID conversion breaks packet routing.

## Test/Build Signals
Signals include AH create/modify/query tests, UD sends with AH objects and embedded AVs, RC/UC traffic using `pri_av`, IPv4 and IPv6 GID paths, and invalid sgid/network-type rejection.
