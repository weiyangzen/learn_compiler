# Research: sources/linux/drivers/message/fusion/lsi/mpi_targ.h

## Purpose

`mpi_targ.h` defines MPI target-mode message layouts for posting command buffers, receiving target commands, assisting data movement, sending status, aborting target-mode work, and decoding compact target-mode context replies. It covers SPI, FCP, and SAS SSP target command/status formats.

## Important APIs/Data Structures

- `CMD_BUFFER_DESCRIPTOR` describes posted command buffers by `IoIndex` and 32-bit or 64-bit physical address.
- `MSG_TARGET_CMD_BUFFER_POST_REQUEST`, `MSG_TARGET_CMD_BUF_POST_BASE_REQUEST`, and `MSG_TARGET_CMD_BUF_POST_LIST_REQUEST` define three ways to publish target command buffers to firmware.
- Reply/error structures include `MSG_TARGET_CMD_BUFFER_POST_REPLY`, `MSG_TARGET_CMD_BUFFER_POST_BASE_LIST_REPLY`, `MSG_TARGET_CMD_BUFFER_POST_ERROR_REPLY`, and the obsolete `MSG_PRIORITY_CMD_RECEIVED_REPLY`.
- Command-buffer formats include `MPI_TARGET_FCP_CMD_BUFFER`, `MPI_TARGET_SCSI_SPI_CMD_BUFFER`, `MPI_TARGET_SSP_CMD_BUFFER`, and `MPI_TARGET_SSP_TASK_BUFFER`.
- `MSG_TARGET_ASSIST_REQUEST` describes data movement for target I/O; `MSG_TARGET_ASSIST_EXT_REQUEST` adds bidirectional, multicast, SGL offset chain, and EEDP/T10 protection fields.
- `MSG_TARGET_STATUS_SEND_REQUEST` sends target status and optional status data; status IU structures include `MPI_TARGET_FCP_RSP_BUFFER`, `MPI_TARGET_SCSI_SPI_STATUS_IU`, and `MPI_TARGET_SSP_RSP_IU`.
- `MSG_TARGET_MODE_ABORT_REQUEST` and reply structures abort all command buffers, all I/O, exact I/O, or an exact I/O request.
- Context macros such as `GET_IO_INDEX`, `GET_INITIATOR_INDEX`, `GET_ALIAS`, and `GET_PORT` decode packed target-mode reply words, with legacy MPI v1.0 helpers also retained.

## Control Flow

Target mode starts by posting command buffers. Firmware fills or references a command buffer and reports context in a reply word. The driver decodes the I/O index, initiator index, alias, and port, then either issues target assist messages for data movement, sends target status, or aborts work. Extended assist handles protected or bidirectional transfers. Status send can optionally repost a command buffer to keep the receive pool populated.

## Dependencies

The header depends on MPI scalar types, `MPI_POINTER`, `SGE_IO_UNION`, and `SGE_SIMPLE_UNION`. It shares `IOCStatus`/`IOCLogInfo` reply handling with generic MPI messages and uses target-related SAS log codes from `mpi_log_sas.h` for termination diagnostics.

## Integration Points

It integrates with target-mode queue management, DMA buffer mapping, SCSI/FCP/SSP command decoding, T10 EEDP protection handling, and completion processing. The reply-word macros are key integration points because they map firmware completions back to host-owned buffer slots and initiators.

## Risks

- Structures describe firmware wire/DMA layout; changing field order, padding, or array sizes breaks target-mode ABI.
- Big-endian status IU comments are important on little-endian hosts. Consumers must write status fields in the order expected by the protocol, not reinterpret them as host-endian integers without care.
- The `SET_*` macros mutate their first argument and require clean lvalue usage.
- The base/list posting mechanisms depend on correct command buffer length, offset, count, and physical address mapping; incorrect values can make firmware DMA into wrong memory.
- Extended assist EEDP flags combine operation, check bits, and increment/pass-reference controls. Invalid combinations can break protection-information handling.

## Test/Build Signals

Build signals include successful compilation with SGL definitions and target-mode users. Runtime signals include successful command-buffer posting, correct reply-word decoding, accurate data transfer counts in `MSG_TARGET_ERROR_REPLY`, valid status IU delivery for FCP/SPI/SSP, and expected abort counts for target-mode abort requests.
