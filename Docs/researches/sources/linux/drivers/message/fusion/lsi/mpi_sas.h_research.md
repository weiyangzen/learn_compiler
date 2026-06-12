# Research: sources/linux/drivers/message/fusion/lsi/mpi_sas.h

## Purpose

`mpi_sas.h` defines SAS-specific MPI statuses, device-info bits, SMP passthrough, SATA passthrough, and SAS IO Unit Control messages. It is the main protocol surface for host drivers to issue SAS/SATA management commands and control SAS PHY/device behavior.

## Important APIs/Data Structures

- `MPI_SASSTATUS_*` constants identify SAS completion causes such as invalid frames, bad destinations, unsupported rates/protocols, short/long information units, transfer-ready errors, data length/offset errors, NAK, connection failure, and initiator response timeout.
- `MPI_SAS_DEVICE_INFO_*` bits classify device capabilities and type: SEP, ATAPI, LSI, direct attach, SSP/STP/SMP target or initiator, SATA device/host, and end-device/expander type.
- `MSG_SMP_PASSTHROUGH_REQUEST` and reply structures send SMP frames to a SAS address, with immediate mode and connection-rate controls.
- `MSG_SATA_PASSTHROUGH_REQUEST` and reply structures send SATA FIS commands, with flags for reset, execute diagnostics, DMA/PIO, packet command, queued DMA, read/write direction, and vendor-unique behavior.
- `MSG_SAS_IOUNIT_CONTROL_REQUEST` and reply structures control PHY and IOC operations: clear not-present/persistent state, PHY link or hard reset, clear error log, map current topology, send primitives, force discovery, transmit port select/remove-device signals, and set IOC parameters.

## Control Flow

SMP and SATA passthrough flows build a request with a target address or bus/target, desired connection rate, command payload, and SGL; firmware returns SAS status, IOC status, log information, and response/status data. SAS IO Unit Control is a command/reply flow for topology and PHY state changes, often followed by asynchronous events defined in `mpi_ioc.h`.

## Dependencies

The header depends on MPI base types, `MPI_POINTER`, and `SGE_SIMPLE_UNION`. It shares status and log handling with generic MPI replies and relies on SAS event definitions in `mpi_ioc.h` for topology changes triggered by control operations.

## Integration Points

This file integrates with discovery, expander management, SATA device handling, SMP routing, and PHY reset paths. `DeviceInfo` bit definitions are shared conceptually with SAS device-status events and SAS IO Unit configuration pages, so decoders should use the same masks across config and event paths.

## Risks

- SATA passthrough flags must accurately describe the FIS and data movement; mismatched read/write/DMA/PIO flags can produce failed commands or corrupt transfers.
- SAS addresses use split `U64` layout from `mpi_type.h`, so endian and field-order assumptions matter when logging or comparing addresses.
- `MPI_SAS_OP_TRANSMIT_REMOVE_DEVICE` is marked obsolete and aliases `MPI_SAS_OP_REMOVE_DEVICE`; new code should use the current name while preserving compatibility.
- Device type is encoded in a low-bit mask while capabilities use higher bits; decoders must mask rather than compare the whole field directly.

## Test/Build Signals

Compile checks should catch missing SGL or type definitions. Runtime signals include SMP passthrough returning expected response lengths, SATA passthrough reporting accurate status FIS and transfer count, IO Unit Control replies with success `IOCStatus`, and subsequent SAS discovery/device events matching the requested operation.
