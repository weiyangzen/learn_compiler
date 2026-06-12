# Research: sources/linux/include/net/phonet/gprs.h

## Purpose
Declares the small GPRS-facing PEP socket API used by Phonet packet exchange over sockets.

## Important APIs/Data Structures
`pep_writeable`, `pep_write`, `pep_read`, `gprs_attach`, and `gprs_detach`.

Source inventory: 2 structs, 0 enums, 0 callback typedefs, 0 macros, and 5 function declarations or inline helpers. Representative structs: `sock`, `sk_buff`. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `pep_writeable`, `pep_write`, `pep_read`, `gprs_attach`, `gprs_detach`.

## Control Flow
GPRS support attaches to a socket, checks whether the PEP side can accept writes, moves SKBs through PEP read/write helpers, and detaches when the socket is torn down.

## Dependencies
The header has no direct `#include` dependencies beyond its guard. Its include guard is `NET_PHONET_GPRS_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Bridges Phonet PEP sockets with GPRS-specific attachment and data transfer code.

## Risks
The header exposes only socket/SKB contracts, so implementation must enforce socket state and SKB ownership rules; callers cannot infer buffering semantics from this header alone.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/phonet/gprs.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
