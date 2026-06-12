# Research: sources/linux/include/rdma/ibta_vol1_c12.h

## Purpose
This header encodes IBTA Volume 1 Chapter 12 Communication Management message layouts as generated field descriptors and packed message structs. It is a wire-format description for CM REQ, MRA, REJ, REP, RTU, DREQ, DREP, LAP, APR, SIDR_REQ, and SIDR_REP messages.

## Important APIs/Data Structures
`CM_FIELD_*` macros wrap `IBA_FIELD_*` and account for the leading `struct ib_mad_hdr`. `CM_STRUCT` declares message structs with an MAD header and payload storage. Field constants such as `CM_REQ_LOCAL_COMM_ID`, `CM_REQ_SERVICE_ID`, `CM_REP_LOCAL_QPN`, `CM_DREQ_REMOTE_QPN_EECN`, and `CM_SIDR_REP_PRIVATE_DATA` are consumed through `IBA_GET`, `IBA_SET`, and memory helpers.

## Control Flow
The file has no executable control flow. CM code treats a packet buffer as one of the declared `cm_*_msg` structs and uses the field descriptors to read or write exact bit ranges relative to the MAD header.

## Dependencies
It depends on `rdma/iba.h`, `struct ib_mad_hdr`, `union ib_gid`, build-time size checks, and InfiniBand CM wire-format constants from the specification.

## Integration Points
The IB CM implementation uses these descriptors when building outgoing CM MADs and parsing incoming CM MADs. It integrates with the generic IBA helpers instead of exposing typed C members for every bitfield.

## Risks
This is wire-format sensitive. Any incorrect offset, width, total length, or private-data size corrupts connection-management packets and can break interoperability. Because many fields are sub-byte or non-aligned multi-byte values, endian and mask mistakes are particularly likely to pass compilation but fail on the wire.

## Test/Build Signals
Useful signals are compile checks from `CM_STRUCT` sizes and integration builds of IB CM. Runtime tests should cover golden-byte encode/decode for every CM message type, connection setup and teardown over IB/RoCE, reject paths with ARI/private data, SIDR request/reply, and alternate path LAP/APR handling.
