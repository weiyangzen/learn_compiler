# Research: sources/linux/include/uapi/linux/if_fc.h

## Purpose
This header defines Fibre Channel link-layer header constants and simple header structures used by Linux UAPI consumers.

## Important APIs and Data Structures
`FC_ALEN`, `FC_ID_LEN`, and `FC_HLEN` define address and header lengths. `EXTENDED_SAP` and `UI_CMD` define LLC/SNAP values. `struct fch_hdr` carries destination/source FC IDs, and `struct fcllc` carries DSAP, SSAP, control, and protocol bytes.

## Control Flow
Packet parsing reads the Fibre Channel header, then the LLC/SNAP header, and dispatches based on the encapsulated protocol bytes.

## Dependencies
It includes `<linux/types.h>`.

## Integration Points
It integrates with Fibre Channel network interfaces and packet decoders that need FC-over-network framing definitions.

## Risks
FC IDs are three-byte values, not Ethernet MAC addresses. Consumers must use the defined lengths and not substitute Ethernet assumptions even though some constants mirror Ethernet sizes.

## Test and Build Signals
Build signals include FC network tooling or drivers compiling. Runtime signals include correct header length calculation, FC ID parsing, and LLC/SNAP protocol dispatch.
