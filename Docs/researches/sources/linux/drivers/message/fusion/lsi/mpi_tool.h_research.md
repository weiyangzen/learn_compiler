# Research: sources/linux/drivers/message/fusion/lsi/mpi_tool.h

## Purpose

`mpi_tool.h` defines Fusion MPT toolbox and diagnostic message layouts. These messages support cleanup of persistent storage, memory moves, diagnostic data upload, ISTWI read/write operations, Fibre Channel management, beacon control, diagnostic buffer posting, and diagnostic buffer release.

## Important APIs/Data Structures

- Toolbox tool selectors include clean, memory move, diagnostic data upload, ISTWI read/write, FC management, and beacon.
- `MSG_TOOLBOX_REPLY` is the common toolbox reply carrying `Tool`, `IOCStatus`, and `IOCLogInfo`.
- `MSG_TOOLBOX_CLEAN_REQUEST` uses `Flags` to clean NVRAM, SEEPROM, flash, bootloader, firmware backup/current images, persistent pages, manufacturing pages, and boot services.
- `MSG_TOOLBOX_MEM_MOVE_REQUEST` and `MSG_TOOLBOX_DIAG_DATA_UPLOAD_REQUEST` are SGL-backed operations for memory movement and diagnostic capture.
- `DIAG_DATA_UPLOAD_HEADER` describes uploaded diagnostic payload length and format; formats include SCSI printf, SCSI 2/3, and FC trace.
- `MSG_TOOLBOX_ISTWI_READ_WRITE_REQUEST` describes bus, address width, device address, register/address bytes, data length, direction, and SGL.
- FC management action-info structures and `MSG_TOOLBOX_FC_MANAGE_REQUEST` support discovery by all/PID/bus-target and max-frame-size changes.
- `MSG_TOOLBOX_BEACON_REQUEST` toggles beacon mode for a connection/port.
- `MSG_DIAG_BUFFER_POST_REQUEST` and `MSG_DIAG_RELEASE_REQUEST` manage trace, snapshot, and extended diagnostic buffers.

## Control Flow

Toolbox flows are command/reply interactions selected by the `Tool` field. A driver submits the specific request, optional SGL-backed payload or buffer address is used by firmware, and the reply reports generic IOC status/log detail. Diagnostic buffer post establishes a firmware-owned diagnostic target buffer; diagnostic release tears it down.

## Dependencies

The header depends on MPI base types, `MPI_POINTER`, `SGE_SIMPLE_UNION`, and `U64` for buffer addresses. Reply interpretation depends on generic `IOCStatus` and protocol-specific `IOCLogInfo` decoders.

## Integration Points

It integrates with adapter maintenance, firmware diagnostics, manufacturing/persistent-page handling, FC topology management, ISTWI-attached devices, and host diagnostic tooling. The diagnostic buffer constants connect to IOC capabilities in `mpi_ioc.h` such as trace, snapshot, and extended buffer support.

## Risks

- Clean flags can erase persistent adapter state or firmware regions; callers must gate these operations carefully.
- Diagnostic and memory-move requests rely on correct SGL construction and buffer lifetime.
- ISTWI accesses are low-level bus operations; incorrect addresses or lengths can affect attached management devices.
- Diagnostic buffer type count is fixed at three; array users must stay synchronized with `MPI_DIAG_BUF_TYPE_COUNT`.
- FC management action-info is a union, so the selected action must match the populated union member.

## Test/Build Signals

Build signals include resolution of SGL and `U64` definitions. Runtime signals include successful toolbox replies, correct diagnostic upload headers and lengths, trace/snapshot buffer post replies with expected transfer length, ISTWI read/write data integrity, and beacon mode changes reflected by hardware or firmware status.
