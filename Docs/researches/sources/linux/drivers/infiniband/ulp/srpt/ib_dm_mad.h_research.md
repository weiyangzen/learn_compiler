# Research: sources/linux/drivers/infiniband/ulp/srpt/ib_dm_mad.h

## Purpose
This header defines the InfiniBand Device Management MAD constants and payload structures that the SRPT target uses for discovery responses.

## Important APIs/Data Structures
The status and attribute constants cover unsupported methods, invalid fields, missing I/O controllers, and the supported Device Management attributes: ClassPortInfo, IOUnitInfo, IOControllerProfile, and ServiceEntries.

The key structures are `struct ib_dm_mad`, `struct ib_dm_iou_info`, `struct ib_dm_ioc_profile`, `struct ib_dm_svc_entry`, and `struct ib_dm_svc_entries`. `struct ib_dm_mad` combines an MAD header, RMPP header, local device-management header padding, and the fixed device-management data payload.

## Control Flow
This file has no executable control flow. `ib_srpt.c` fills these structures in response to incoming Device Management GET MADs and posts them through the IB MAD agent.

## Dependencies
The header depends on Linux integer types and `<rdma/ib_mad.h>` for MAD header sizes, RMPP headers, class-port information, and InfiniBand management constants.

## Integration Points
`ib_srpt.h` includes this file, and `ib_srpt.c` uses the structures in `srpt_get_class_port_info()`, `srpt_get_iou()`, `srpt_get_ioc()`, `srpt_get_svc_entries()`, and `srpt_mad_recv_handler()`. These structures form the discovery contract that lets SRP initiators learn service IDs and SRPT capabilities.

## Risks
Wire-format size and offset expectations are strict. `ib_srpt.c` relies on `offsetof(struct ib_dm_mad, data) == IB_MGMT_DEVICE_HDR`; changing layout can break MAD responses. Endianness annotations must remain correct because these payloads are sent on the wire.

## Test/Build Signals
Compile success verifies type availability. Runtime validation comes from successful Device Management MAD discovery by initiators and from the `BUILD_BUG_ON()` offset check in `ib_srpt.c`.
