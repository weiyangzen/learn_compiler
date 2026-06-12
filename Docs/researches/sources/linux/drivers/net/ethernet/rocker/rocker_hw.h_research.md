# Research: sources/linux/drivers/net/ethernet/rocker/rocker_hw.h

## Purpose
This header defines the Rocker hardware ABI: PCI device id, BAR layout, MSI-X vector layout, DMA ring registers, descriptor and TLV formats, command/event/RX/TX TLV ids, OF-DPA flow and group ids, group-id encoding helpers, and global control registers.

## Important APIs/Data Structures
The file defines hardware return codes, the Red Hat Rocker PCI device id, maximum front-panel ports, BAR0 size, MSI-X vector macros, test registers, DMA ring registers, DMA ring type ids, ring size limits, and default descriptor sizes.

`struct rocker_desc` is the hardware DMA descriptor format with buffer address, cookie, buffer size, TLV size, reserved fields, and completion error. `struct rocker_tlv` is the generic TLV header used in command, event, RX, and TX payloads.

Command TLV enums cover command type, port settings, port stats, OF-DPA flows, and OF-DPA groups. Event TLVs cover link change and MAC/VLAN learned events. RX/TX TLVs describe packet flags, checksums, fragments, offload kind, TSO metadata, and fragment arrays. OF-DPA enums describe table IDs, flow stats, group types, overlay types, and group-id bit encodings.

## Control Flow
The header has no executable flow. Its constants are consumed by Rocker implementation files when programming DMA rings, parsing events, preparing commands, building RX/TX descriptors, and encoding or decoding OF-DPA flow/group operations.

## Dependencies
The header includes `<linux/types.h>` and uses kernel bit macros such as `BIT()`. Several macros expect network byte-order helpers such as `ntohs()` to be visible in the including translation unit.

## Integration Points
`rocker.h` includes this header for descriptor and hardware constants. The Rocker core uses the register offsets and DMA types to set up command, event, TX, and RX rings. The OF-DPA implementation uses the command TLVs, table IDs, and group macros to program switch pipeline entries.

## Risks
This file is an ABI contract with the Rocker device model; incorrect register offsets, vector calculations, TLV ids, or descriptor layout will break hardware communication. There are two visible typo-like issues: `ROCKER_TX_OFFLOAD_TCP_UDP_CSUM` is defined twice, and `ROCKER_GROUP_VLAN_GET()` references `ROCKER_GROUP_VLAN_ID_MASK` and `ROCKER_GROUP_VLAN_ID_SHIFT`, while this header defines `ROCKER_GROUP_VLAN_MASK` and `ROCKER_GROUP_VLAN_SHIFT`. These may be benign if unused or caught elsewhere, but they are maintenance risks.

## Test/Build Signals
Build signals include successful compilation of Rocker core and OF-DPA sources against these macros. Runtime validation includes PCI probe reading expected BAR/register values, MSI-X vector allocation matching port count, DMA rings accepting descriptors, command TLVs completing without hardware errors, RX/TX TLVs parsing packets correctly, and OF-DPA group IDs encoding expected type/VLAN/port/index fields.
