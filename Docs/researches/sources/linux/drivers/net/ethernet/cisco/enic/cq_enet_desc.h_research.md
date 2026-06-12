# Research: sources/linux/drivers/net/ethernet/cisco/enic/cq_enet_desc.h

## Purpose
This header defines Ethernet-specific Cisco vNIC completion queue descriptor layouts and bit masks for transmit completions and receive completions of 16, 32, and 64 bytes.

## Important APIs/data structures
`struct cq_enet_wq_desc` represents a 16-byte Ethernet work queue completion. `struct cq_enet_rq_desc`, `struct cq_enet_rq_desc_32`, and `struct cq_enet_rq_desc_64` describe receive completions with base fields for completed index, queue/RSS flags, RSS hash, byte count/truncation/VLAN flags, VLAN TCI, checksum/FCoE flags, and type/color. Capability macros describe supported receive CQ entry sizes. Flag and mask macros decode SOP/EOP, ingress port, FCoE, RSS type, checksum status, bytes written, truncation, VLAN stripping, VLAN tag fields, FCoE SOF/EOF, TCP/UDP/IP flags, fragment state, and FCS state.

## Control flow
The header contains no functions. Runtime code uses these definitions to parse receive completions, decide packet length, checksum state, VLAN handling, RSS hash reporting, encapsulation/offload status, and completion ownership.

## Dependencies
It includes `cq_desc.h` for base CQ definitions and relies on Linux endian integer types and `BIT()` macros through consumers. The descriptors are consumed by the enic receive and completion-queue implementation included in the driver build.

## Integration points
`enic_main.c` includes this header and uses the CQ entry size model when probing capabilities through `enic_ext_cq`. The receive path in the enic build interprets these descriptors to feed netdev/NAPI and statistics.

## Risks
This is a hardware/firmware ABI header. Any layout or mask change can corrupt packet length, checksum offload, VLAN stripping, RSS, or completion ownership decisions. The 16/32/64-byte variants must stay compatible with firmware-advertised entry-size capabilities.

## Test/build signals
Build signals are successful compilation of enic CQ/RQ code. Runtime signals include correct RX packet lengths, VLAN tags, checksum-unnecessary markings, RSS hash delivery, and no descriptor skip/truncation anomalies except for real hardware errors.
