# Research: sources/linux/include/uapi/linux/ublk_cmd.h

## Purpose
This header defines the user block device control and I/O ABI used between a ublk server and the kernel driver. It covers device lifecycle commands, io_uring command payloads, device parameters, feature flags, batched I/O, zero-copy buffer registration, and shared-memory zero-copy address encoding.

## Important APIs/Data Structures
Control ioctls include `UBLK_U_CMD_ADD_DEV`, `UBLK_U_CMD_START_DEV`, `UBLK_U_CMD_SET_PARAMS`, recovery commands, feature probing, quiesce/stop commands, and shared memory buffer registration commands. I/O commands include `UBLK_U_IO_FETCH_REQ`, `UBLK_U_IO_COMMIT_AND_FETCH_REQ`, `UBLK_U_IO_REGISTER_IO_BUF`, batched prep/commit/fetch commands, and result codes such as `UBLK_IO_RES_OK` and `UBLK_IO_RES_ABORT`. Key structures are `ublksrv_ctrl_cmd`, `ublksrv_ctrl_dev_info`, `ublksrv_io_desc`, `ublksrv_io_cmd`, `ublk_batch_io`, `ublk_params`, and specialized parameter blocks. Inline helpers extract op/flags, pack auto buffer registration into `sqe->addr`, and encode/decode shared-memory zero-copy addresses.

## Control Flow
Userspace creates and configures a device through control commands, starts queues, fetches I/O through io_uring command operations, services each request, and commits a result while optionally fetching the next request. Feature flags alter the path for recovery, user-copy, zoned devices, automatic buffer registration, batch I/O, integrity metadata, and shared-memory zero copy.

## Dependencies
It includes `linux/types.h` and relies on ioctl encoding macros and errno constants being available in the including environment.

## Integration Points
The ABI sits between ublk servers, io_uring, block-layer request handling, zoned block definitions, integrity metadata definitions, and `/dev/ublk-control` plus per-device character nodes.

## Risks
This is a dense ABI with many feature interactions. Queue IDs, tags, buffer indexes, and encoded addresses have fixed bit allocations; compatibility requires reserved fields to be zeroed and optional fields to match negotiated feature flags.

## Test/Build Signals
Build signals include exported-header compilation and structure-size checks on supported architectures. Runtime signals include feature negotiation, add/start/stop lifecycle tests, request fetch/commit loops, zoned and integrity parameter validation, and zero-copy buffer registration success/failure handling.
