# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/mbox.h

## Purpose
This header defines the RVU mailbox ABI: shared memory layout, directions, message ID tables, transport structs, helper prototypes, error-code ranges, and request/response payloads for generic RVU, CGX/RPM, NPA, NIX, NPC, CPT, SDP, MCS, and representor events. It is the central interface between PF/VF drivers and the AF service code.

## Important APIs and Data Structures
- Transport constants define `MBOX_SIZE`, down/up RX/TX window offsets and sizes, interrupt bits, response timeout, message alignment, and direction IDs.
- `struct otx2_mbox_dev`, `struct otx2_mbox`, `struct mbox_hdr`, and `struct mbox_msghdr` define mailbox state and on-wire headers.
- Helper prototypes expose reset, destroy, init, region init, send, wait, allocation, response lookup, response checking, invalid replies, non-empty checks, ID-to-name conversion, and trigger-zero waiting.
- `MBOX_MESSAGES`, `MBOX_UP_CGX_MESSAGES`, `MBOX_UP_CPT_MESSAGES`, `MBOX_UP_MCS_MESSAGES`, and `MBOX_UP_REP_MESSAGES` are macro tables that define message IDs, handler-name stems, request types, and response types.
- Enums define MCAM key widths, mailbox message IDs, RVU/NPA/NIX/NPC/CPT/CGX/MCS error codes, NIX vtag types, PTP operations, MCS directions/resources, and MCS control packet rule types.
- Payload structs include resource attach/detach, hardware capability, CGX/RPM link/stats/FEC/pause/PFC/MAC operations, NPA/NIX AQ requests including CN20K context variants, NIX scheduler/vtag/RSS/LF/stat/multicast/IPsec/band-profile requests, NPC MCAM/flow/KEX/CN20K requests, CPT operations, SDP channel info, MCS MACsec operations, and asynchronous event notifications.

## Control Flow
The header supplies data contracts rather than executable flow. Transport functions in `mbox.c` consume the transport structs and helper prototypes. AF dispatcher code outside this file expands the message tables to route message IDs to handlers named by the table entries. Request/response structs are embedded into mailbox shared memory and walked by `next_msgoff` fields.

## Dependencies
It includes Linux Ethernet, size, and ethtool headers plus `rvu_struct.h`, `common.h`, and `cn20k/struct.h`. It depends on hardware context structs from RVU headers, CN20K NIX/NPA context layouts, kernel bit macros, endian types, and `__ETHTOOL_DECLARE_LINK_MODE_MASK`.

## Integration Points
`mbox.c` implements the declared transport helpers and uses message tables for `otx2_mbox_id2name()`. AF mailbox handlers are linked by the message ID macros and typed request/response names. CN20K NPC code uses CN20K-specific NPC payloads such as `struct cn20k_mcam_entry`, `struct npc_cn20k_mcam_write_entry_req`, and KEX/free-count responses. NIX/NPA AQ handlers use the CN20K structs included from `cn20k/struct.h`.

## Risks
- This is a shared ABI header; changing IDs, struct sizes, field order, or semantics can break AF/PF/VF compatibility.
- The macro message tables are powerful but easy to mis-edit: handler names, request types, and response types must stay synchronized with actual implementation functions.
- Many payloads contain reserved fields for ABI growth; callers must zero them to avoid future incompatibilities.
- Some structs carry pointers, such as `cpt_rd_wr_reg_msg.ret_val`, which are meaningful only within trusted in-kernel contexts and should not be treated like hardware-shared DMA addresses.
- CN20K variants coexist with older CN10K/OTX2 structs, so handlers must gate by device generation before interpreting variant-specific payloads.

## Test/Build Signals
Build success validates that every referenced type is available and that message enum generation compiles. Runtime signals include successful READY exchange, resource attach/detach, CGX link operations, NPA/NIX/NPC/CPT/SDP/MCS mailbox commands, CN20K-specific AQ and NPC commands, upward link/CPT/MCS/representor events, and stable tracing/name lookup for all message IDs.
