# Research: sources/linux/drivers/net/ethernet/cisco/enic/cq_desc.h

## Purpose
This header defines the base completion queue descriptor layout and common descriptor type/mask constants for Cisco vNIC completion queues.

## Important APIs/data structures
`enum cq_desc_types` enumerates completion descriptor types, including Ethernet work queue completions and receive queue completions. `struct cq_desc` is the 16-byte generic completion descriptor with `completed_index`, `q_number`, an 11-byte type-specific area, and `type_color`. Masks define bit widths for descriptor type, color, queue number, completed index, and fetch-index bits for wider CQ entries.

## Control flow
The header has no executable flow. It enables CQ consumers to decode a completion descriptor's type, queue number, completed index, and color ownership bit before dispatching to type-specific layouts.

## Dependencies
It depends on Linux integer types and `BIT()` availability through consumers. `cq_enet_desc.h` includes it to define Ethernet-specific CQ descriptors.

## Integration points
This is the common descriptor contract for vNIC completion processing. In this file set it is directly included by `cq_enet_desc.h`, which supplies enic RX/TX completion layouts used by enic queue code and the main poll paths.

## Risks
The structure is hardware ABI. Field size, order, endian annotations, and bit masks must match firmware/device writes. The `type_specfic` spelling is embedded in the struct field name and should not be casually changed.

## Test/build signals
Build signals are successful inclusion by Ethernet CQ descriptor and vNIC CQ code. Runtime signals are correct completion dispatch and absence of queue index/color mismatches in RX/TX processing.
