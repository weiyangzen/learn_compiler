# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_pfvf_mbox.h

## Purpose
This header defines the PF/VF mailbox ABI as seen by the PF driver. It provides protocol versions, opcodes, response types, status values, link enums, payload limits, the 64-bit command/response word layout, and PF-side mailbox function prototypes.

## Important APIs/Data Structures
The key data structure is `union octep_pfvf_mbox_word`, with views for generic data, version negotiation, MAC, MTU, link state/status, firmware info, and offload configuration. Important constants include `OCTEP_PFVF_MBOX_VERSION_CURRENT`, `OCTEP_PFVF_MBOX_MAX_DATA_SIZE`, `OCTEP_PFVF_MBOX_MORE_FRAG_FLAG`, and `OCTEON_PFVF_FLAG_MAC_SET_BY_PF`. Public declarations expose setup, delete, work handler, and notification APIs.

## Control Flow
The header encodes the state machine rather than implementing it. Commands are sent as `OCTEP_PFVF_MBOX_TYPE_CMD`, PF replies are ACK or NACK, and large data reads use an initial length response followed by repeated fragment commands marked with `OCTEP_PFVF_MBOX_MORE_FRAG_FLAG`.

## Dependencies
It relies on Linux integer and bit macros through the including files. It is tied to `struct octep_device` and `struct octep_ctrl_mbox_msg` declarations supplied elsewhere in the PF driver.

## Integration Points
The ABI must match `octep_vf_mbox.h` exactly for shared opcodes, bitfields, and payload interpretation. PF implementation uses this header to serve VF requests, while main PF code uses `OCTEON_PFVF_FLAG_MAC_SET_BY_PF` for administrative VF MAC state.

## Risks
Packed bitfields in a union are sensitive to compiler and endian assumptions; both PF and VF must be built with compatible layout. Adding a command requires updating version enums, opcode tables, and both PF/VF implementations. The 6-byte data payload forces fragmentation for structs, so size changes to link or stats structures can expose buffer limit problems.

## Test/Build Signals
Compile-time validation is mainly successful PF/VF builds and matching switch coverage in the implementations. Runtime validation is successful mailbox version negotiation, ACK/NACK behavior, and correct delivery of MAC/MTU/link/offload commands.
