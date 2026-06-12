# Research: sources/linux/drivers/usb/gadget/function/ndis.h

## Purpose
`ndis.h` provides a small subset of NDIS power-management and packet-pattern data structures used by the RNDIS gadget implementation. It mirrors host-side NDIS wire-layout concepts with little-endian fields where needed.

## Important APIs/data structures
The header defines `enum NDIS_DEVICE_POWER_STATE`, `struct NDIS_PM_WAKE_UP_CAPABILITIES`, `struct NDIS_PNP_CAPABILITIES`, and `struct NDIS_PM_PACKET_PATTERN`. These structures describe device power states, wake-up capabilities, and wake pattern metadata for optional RNDIS/NDIS power-management OIDs.

## Control flow
There is no executable control flow. The structures are included by `rndis.h`, and conditional RNDIS PM support can reference them when handling host OID requests.

## Dependencies
The file depends on fixed-width little-endian kernel integer types such as `__le32`. It intentionally avoids broader network or USB headers.

## Integration points
Its direct integration point in this subset is `rndis.h`, which includes it alongside Linux RNDIS definitions and `u_ether.h`. The optional RNDIS PM OID list in `rndis.c` is the main consumer context.

## Risks
The structures must stay wire-compatible with NDIS expectations. Power-management support is conditional and comments in `rndis.c` indicate ambiguity around the exact behavior, so adding handlers should be tested against actual Windows hosts.

## Test/build signals
Build signals are compile-time only unless RNDIS PM options are enabled. Runtime validation would involve host OID queries for PNP capabilities, power state changes, or wake-pattern operations.
