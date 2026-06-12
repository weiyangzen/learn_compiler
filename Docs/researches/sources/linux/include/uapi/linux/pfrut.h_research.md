# Research: sources/linux/include/uapi/linux/pfrut.h

## Purpose
This header defines ioctl and structure ABI for Platform Firmware Runtime Update and associated telemetry logging.

## Important APIs/Data Structures
PFRU ioctls include `PFRU_IOC_SET_REV`, `PFRU_IOC_STAGE`, `PFRU_IOC_ACTIVATE`, `PFRU_IOC_STAGE_ACTIVATE`, and `PFRU_IOC_QUERY_CAP`. Telemetry ioctls include `PFRT_LOG_IOC_SET_INFO`, `PFRT_LOG_IOC_GET_INFO`, and `PFRT_LOG_IOC_GET_DATA_INFO`. Structs describe capsule payload headers, DSM status values, update capability info, communication buffer info, update results, telemetry log data info, and telemetry log settings.

## Control Flow
Userspace queries capability, sets a revision, stages a capsule image in the platform communication buffer, activates it, or combines staging and activation. Telemetry callers set or query log metadata and retrieve physical buffer information for log data chunks. Return codes and embedded status fields report DSM and platform-specific outcomes.

## Dependencies
The header includes `<linux/ioctl.h>` and `<linux/types.h>`. It uses fixed-size GUID buffers as 16-byte arrays and fixed-width integer timing/status fields.

## Integration Points
The ABI integrates firmware update tools with the PFRU kernel driver and platform firmware DSM methods. Telemetry structures provide access to PFRT log metadata and buffers.

## Risks
Firmware runtime updates can have platform-wide effects. Callers must validate capsule header fields, platform IDs, anti-rollback runtime versions, and secure version numbers. Several structures expose physical addresses split into fields named `addr_lo`/`addr_hi` but typed as `__u64`, so consumers must follow driver documentation for interpretation.

## Test/Build Signals
Build tests verify ioctl and struct availability. Runtime tests should query capabilities and log info on supported hardware, validate error paths for invalid revisions, and reserve destructive stage/activate tests for controlled firmware update environments.
