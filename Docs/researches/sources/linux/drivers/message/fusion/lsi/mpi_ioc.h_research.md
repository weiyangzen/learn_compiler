# Research: sources/linux/drivers/message/fusion/lsi/mpi_ioc.h

## Purpose

`mpi_ioc.h` defines core Fusion MPT IOC, port, event, firmware download, and firmware upload message contracts. It is the central lifecycle and event ABI for initializing an IOC, discovering capabilities, enabling ports, subscribing to asynchronous events, acknowledging events, and transferring firmware images.

## Important APIs/Data Structures

- `MSG_IOC_INIT` and `MSG_IOC_INIT_REPLY` initialize the controller with originator, frame sizes, high address fields, reply FIFO signaling address, host page buffer SGE, and protocol/header versions.
- `MSG_IOC_FACTS` and `MSG_IOC_FACTS_REPLY` expose firmware/header versions, exception flags, queue depths, request/reply frame sizing, product ID, port count, event state, firmware image size, capabilities, host page buffer details, and reply FIFO host signaling address.
- `MSG_PORT_FACTS`, `MSG_PORT_FACTS_REPLY`, `MSG_PORT_ENABLE`, and `MSG_PORT_ENABLE_REPLY` describe per-port type, protocol support, target/init/LAN capabilities, maximum devices, posted command buffers, persistent IDs, LAN buckets, and initiators.
- `MSG_EVENT_NOTIFY`, `MSG_EVENT_NOTIFY_REPLY`, `MSG_EVENT_ACK`, and `MSG_EVENT_ACK_REPLY` control event subscription and acknowledgement.
- Event IDs cover log data, state changes, unit attention, bus resets, rescans, FC link/loop/logout changes, integrated RAID, SCSI/SAS device status, queue full, persistent table full, SAS discovery/PHY/SMP/expander events, broadcast primitives, initiator table overflow, and log-entry added.
- Event data structures include SCSI, SAS device status, queue full, RAID/IR2, link/loop/logout, SAS SES, SAS broadcast primitive, SAS PHY link status, SAS discovery/error, SAS SMP error, SAS initiator status/table overflow, and SAS expander status.
- Firmware message structures include `MSG_FW_DOWNLOAD`, `FW_DOWNLOAD_TCSGE`, `MSG_FW_UPLOAD`, `FW_UPLOAD_TCSGE`, and replies.
- Firmware image metadata is described by `MPI_FW_HEADER`, `MPI_FW_VERSION`, and `MPI_EXT_IMAGE_HEADER`, with signature, product type/family, image type, image size, load address, and chained-image offsets.

## Control Flow

The IOC lifecycle begins with IOC facts discovery, initialization, and port facts/enable requests. Once operational, the driver enables event notification and receives variable-length event replies. If `AckRequired` is set, it sends `MSG_EVENT_ACK` with the event and context. Firmware transfer flows use download/upload requests with SGL/TCSGE metadata and image-type constants; downloads can mark the last segment with `MPI_FW_DOWNLOAD_MSGFLGS_LAST_SEGMENT`.

## Dependencies

This header depends on MPI base types and SGL unions such as `SGE_SIMPLE_UNION` and `SGE_MPI_UNION`. It also relies on generic MPI function/status definitions from the broader MPI header set. SAS event structures share device-info semantics with `mpi_sas.h`, and RAID/IR event reason codes integrate with RAID operations defined in `mpi_raid.h`.

## Integration Points

`mpi_ioc.h` is an integration hub for almost every Fusion MPT subsystem. Queue sizing from IOC facts drives request/reply allocation; port facts drive protocol-specific driver attachment; event IDs dispatch into SCSI, FC, SAS, RAID, LAN, and target-mode handlers; firmware image headers support update and upload tools; `IOCLogInfo` fields connect to FC/SAS log decoding headers.

## Risks

- Many structures are firmware wire formats with documented offsets; changing field types, adding padding, or normalizing flexible arrays would break ABI.
- `MSG_EVENT_NOTIFY_REPLY` uses `Data[]` as a variable-length event payload; consumers must honor `EventDataLength` and event-specific structure sizes.
- Event reason-code spaces differ by event type. Reusing constants across SCSI, SAS, IR, and expander events can produce wrong handling.
- Firmware image constants and product IDs are part of update safety checks; loose validation risks flashing an incompatible image.
- Some field names retain obsolete or compatibility members, such as the old 16-bit firmware version field and older product IDs, which must remain for protocol compatibility.

## Test/Build Signals

Build signals include successful compilation of all MPI protocol headers that include or use IOC structures. Runtime signals include valid IOC facts after reset, successful IOC init and port enable replies, event notification dispatch with correct acknowledgement behavior, stable queue/frame sizing, and firmware upload/download replies with expected image sizes and `IOCStatus` values.
