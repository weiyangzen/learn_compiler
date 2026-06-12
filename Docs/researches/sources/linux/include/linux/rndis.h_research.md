# Research: sources/linux/include/linux/rndis.h

## Purpose
This header defines Remote NDIS protocol constants used by USB/network gadget and host code. It provides message types, completion codes, status values, media types, packet filters, miniport flags, OIDs, and connection-oriented message identifiers.

## Important APIs/Data Structures
The file is macro-only. Key groups include `RNDIS_MSG_*`, `RNDIS_STATUS_*`, `RNDIS_PHYSICAL_MEDIUM_*`, `RNDIS_MEDIUM_*`, `RNDIS_MEDIA_STATE_*`, `RNDIS_PACKET_TYPE_*`, `RNDIS_MINIPORT_*`, `RNDIS_MAC_OPTION_*`, `RNDIS_OID_GEN_*`, `RNDIS_OID_802_3_*`, `RNDIS_OID_802_11_*`, `RNDIS_OID_PNP_*`, and `REMOTE_CONDIS_*`.

## Control Flow
There is no executable control flow. Protocol implementations use the constants to build and parse RNDIS control messages, answer query/set OIDs, represent link state, report media changes, and configure packet filters.

## Dependencies
This header has no includes in the local file and relies on consumers for integer type context where needed. It mirrors protocol values expected by RNDIS peers.

## Integration Points
USB RNDIS gadget drivers, host-side RNDIS support, and network emulation code use these constants to negotiate device initialization, set packet filters, report statistics, and handle power-management requests.

## Risks
Protocol constants must match peer expectations exactly; typoed or aliased macros can produce wire-incompatible messages. The local snapshot includes `RNDIS_STATUS_WW_INDICATION` referencing `RDIA_SPECIFIC_INDICATION`, which is not defined in this file and should be verified by builds or consumers.

## Test/Build Signals
Compile RNDIS consumers and run protocol negotiation tests covering init, query, set, reset, keepalive, packet-filter setup, media connect/disconnect, statistics OIDs, and PNP wake OIDs.
