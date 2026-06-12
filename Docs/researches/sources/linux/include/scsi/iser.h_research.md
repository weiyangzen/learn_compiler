# Research: sources/linux/include/scsi/iser.h

## Purpose
`iser.h` defines iSCSI Extensions for RDMA connection-manager and control PDU headers, capability flags, opcodes, and version/read-write-valid bits used by iSER initiator and target code.

## Important APIs/Data Structures
Capability flags include initiator-side `ISER_ZBVA_NOT_SUP` and `ISER_SEND_W_INV_NOT_SUP`, plus target-side `ISERT_ZBVA_NOT_USED` and `ISERT_SEND_W_INV_NOT_USED`. Opcode constants distinguish iSCSI control, iSER Hello, and HelloReply messages. Header flags include `ISER_VER`, `ISER_WSV`, and `ISER_RSV`.

`struct iser_cm_hdr` carries connection-management capability flags. `struct iser_ctrl` carries the iSER header for an iSCSI control PDU, including flags, write stag/VA, and read stag/VA.

## Control Flow
Connection setup exchanges CM private data using `iser_cm_hdr` to negotiate zero-based virtual addressing and send-with-invalidate usage. For iSCSI control PDUs over RDMA, `iser_ctrl` tells the peer whether valid read/write steering tags and virtual addresses are present for RDMA data movement.

## Dependencies
The header uses packed structures and big-endian integer types. It is protocol-focused and has no function dependencies.

## Integration Points
iSER transports include this header when mapping iSCSI PDUs onto RDMA queue pairs and memory registrations. It complements `iscsi_proto.h` by adding RDMA-specific steering metadata around iSCSI control PDUs.

## Risks
Flag negotiation must be symmetric between initiator and target or RDMA invalidation/addressing behavior can fail. Stag and VA fields are wire-endian and only meaningful when the corresponding valid bit is set. Packed layout must match the iSER annex exactly.

## Test/Build Signals
Build signals include iSER initiator/target code compiling CM private data and control header handling. Runtime signals include successful login over RDMA, correct negotiation of ZBVA/send-with-invalidate, and data transfers using the advertised RDMA read/write keys and addresses.
