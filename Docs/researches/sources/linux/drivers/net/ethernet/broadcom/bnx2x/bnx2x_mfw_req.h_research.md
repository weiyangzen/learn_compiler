# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_mfw_req.h

## Purpose

`bnx2x_mfw_req.h` defines the bnx2x driver's management-firmware request and report payload formats. It is a contract header rather than an implementation file: the driver and firmware-facing shared-memory code use these structures, opcodes, dimensions, and bit masks to describe Ethernet, FCoE, and iSCSI capabilities or statistics.

The file covers two related firmware data surfaces. The first is global NCSI/OEM FCoE capability reporting, indexed by NVM path and physical port. The second is per-PCI-function `drv_info` reporting, where firmware requests one statistics class and the driver supplies a matching payload through a union.

## Important APIs and Data Structures

- `PORT_0`, `PORT_1`, `PORT_MAX`, and `NVM_PATH_MAX` define fixed two-port and two-path dimensions for firmware-visible arrays.
- `struct fcoe_capabilities` packs FCoE capability limits into four `u32` fields. The first three fields each carry two 16-bit values, with masks and shifts for I/O count, login count, exchange count, NPIV WWN count, target count, and outstanding command count. `capability4` is a flag word for stateful support, stateless support, and "capabilities reported valid".
- `struct glob_ncsi_oem_data` contains a `driver_version`, three reserved `u32` slots, and `fcoe_features[NVM_PATH_MAX][PORT_MAX]`. This is the top-level global OEM/NCSI payload defined by the header.
- `DRV_INFO_CUR_VER` is the current driver-info protocol version, set to `2`.
- `enum drv_info_opcode` selects which member of the reporting union is meaningful: `ETH_STATS_OPCODE`, `FCOE_STATS_OPCODE`, or `ISCSI_STATS_OPCODE`.
- `struct eth_stats_info` describes per-function Ethernet state, including a fixed-length version string, local and additional MAC addresses, negotiated MTU, feature flags, LSO limits, offload connection counts, promiscuous state, TX/RX queue sizes and average depths, IOV offload mode, NetQueue/VMQ count, and VF count.
- Ethernet `feature_flags` bit definitions identify checksum offload, LSO, boot mode, and TOE. Boot mode occupies bits covered by `FEATURE_ETH_BOOTMODE_MASK` and is decoded with `FEATURE_ETH_BOOTMODE_SHIFT` into none, PXE, iSCSI, or FCoE.
- `struct fcoe_stats_info` describes per-function FCoE statistics, including version, MAC addresses, QoS priority, FCoE queue sizes and depths, and split low/high 64-bit counters for frames and bytes.
- `struct iscsi_stats_info` describes per-function iSCSI boot and traffic information, including version, MAC addresses, QoS priority, initiator and target names, target and initiator IP fields, target portal, max frame size, PDU queue sizes and depths, split low/high PDU and byte counters, and a nibble-packed PCP priority map table.
- `union drv_info_to_mcp` overlays the Ethernet, FCoE, and iSCSI report structures so the firmware request opcode determines which payload layout is active.

## Control Flow

This header contains no functions and no runtime control flow. Its implied control flow is protocol-driven:

1. Firmware or management code selects a report class with `enum drv_info_opcode`.
2. Driver code fills the corresponding `union drv_info_to_mcp` member.
3. The payload is interpreted by the management firmware according to the fixed layout and version constants in this header.

For FCoE capability publication, the driver fills `glob_ncsi_oem_data`, including one `fcoe_capabilities` instance for each `[NVM path][port]` entry. Consumers decode the packed fields through the provided masks, shifts, and flag bits.

## Dependencies

The header depends on kernel integer typedefs such as `u8` and `u32` being visible before inclusion. It does not include Linux type headers itself, so it is expected to be included through bnx2x or kernel headers that already establish those types.

The file is guarded by `BNX2X_MFW_REQ_H` and has no direct dependencies on functions, macros, or structures from other bnx2x headers. Its real dependency is the firmware ABI: field order, field width, array dimensions, and bit assignments must match the management firmware's expected mailbox/shared-memory format.

## Integration Points

`bnx2x_mfw_req.h` is intended for inclusion by the bnx2x hardware/software interface layer and the main driver header so the same ABI structures are available wherever management-firmware requests are decoded or answered.

The natural integration boundary is the driver-to-MCP path. `DRV_INFO_CUR_VER`, `drv_info_opcode`, and `union drv_info_to_mcp` define the data the driver reports when firmware requests driver information. `glob_ncsi_oem_data` and `fcoe_capabilities` define the capability data used by the NCSI/OEM management side. The fixed MAC address arrays, split 64-bit counters, packed feature flags, and fixed string buffers are all designed for stable binary exchange rather than flexible in-kernel modeling.

## Risks

- ABI drift is the main risk. Reordering fields, changing array sizes, or replacing fixed-width fields would change the binary layout seen by firmware.
- Endianness and packing assumptions matter. The comments call out big-endian EUI-48 MAC data stored in 8-byte buffers, while the structures use native C integer fields without explicit packing attributes in this file.
- Several 64-bit counters are represented as `_lo` and `_hi` `u32` pairs. Producers and consumers must agree on ordering and snapshot semantics to avoid torn or miscombined counter values.
- `enum drv_info_opcode` has implicit values starting at zero. Any firmware-side expectation of exact numeric opcode values depends on preserving order.
- The feature and capability masks reserve specific bit positions. Incorrect masking or shifting can silently report wrong offload, boot, or FCoE capability state.
- Fixed-size string and address buffers require careful termination and padding behavior by code that fills them; the header specifies sizes but does not enforce content validity.

## Test and Build Signals

There are no direct unit tests or executable code paths in this header. Useful build signals are compile coverage of the bnx2x driver and any translation units that include the bnx2x hardware/software interface headers. Warnings about unknown `u8`/`u32` types, structure member mismatches, or enum/macro redefinitions would indicate integration breakage.

Runtime validation would come from management-firmware interactions that request driver information or consume OEM/NCSI FCoE capability data. Correct acknowledgements and sane reported Ethernet, FCoE, and iSCSI fields are the practical test signals for this ABI header.
