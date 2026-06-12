# Research: sources/linux/include/net/phonet/pep.h

## Purpose
Defines Phonet Pipe End Point socket state, pipe header layout, PEP control constants, flow-control values, and stream proto ops.

## Important APIs/Data Structures
`struct pep_sock`, `struct pnpipehdr`, `pep_sk`, `pnp_hdr`, `phonet_stream_ops`, PEP type constants, control request IDs, pipe states, and `pn_flow_safe`.

Source inventory: 6 structs, 7 enums, 0 callback typedefs, 6 macros, and 2 function declarations or inline helpers. Representative structs: `pep_sock`, `pn_sock`, `hlist_head`, `sock`, `sk_buff_head`, `pnpipehdr`. Representative enums: `(anonymous)`. Representative macros: `PNPIPE_CTRLREQ_MAX`, `other_pep_type`, `MAX_PNPIPE_HEADER`, `PN_PIPE_INVALID_HANDLE`, `PN_PEP_TYPE_COMMON`, `pn_flow_safe`. Representative functions/helpers: `pep_sk`, `pnp_hdr`.

## Control Flow
PEP stream code casts sockets to `pep_sock`, reads or writes `pnpipehdr` at the Phonet message area, tracks pipe handle/state/flow control, and maps control requests/responses across the pipe.

## Dependencies
The header includes `<linux/skbuff.h>`, `<net/phonet/phonet.h>`. Its include guard is `NET_PHONET_PEP_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by Phonet stream sockets, GPRS helpers, PEP control-plane processing, and SKB formatting around `MAX_PHONET_HEADER`.

## Risks
The pipe header is packed around embedded data fields and flow-control bit meanings. Incorrect casting or header sizing can overwrite Phonet headers or mis-handle pipe resets.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/phonet/pep.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
