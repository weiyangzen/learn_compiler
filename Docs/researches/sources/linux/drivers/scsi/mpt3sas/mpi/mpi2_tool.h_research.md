# Research: sources/linux/drivers/scsi/mpt3sas/mpi/mpi2_tool.h

## Purpose

`mpi2_tool.h` defines controller diagnostic and toolbox messages. It covers flash cleanup, memory moves, diagnostic data upload, ISTWI/I2C-style reads and writes, port beacon control, diagnostic CLI commands, console text display, PCIe backend lane margining, diagnostic buffer posting, and diagnostic buffer release.

## Important APIs/Data Structures

- Toolbox tool IDs select clean, memory move, diagnostic upload, ISTWI read/write, beacon, diagnostic CLI, text display, and MPI v2.6 lane margining operations.
- `MPI2_TOOLBOX_REPLY` is the common reply header for many toolbox commands and carries `IOCStatus` and `IOCLogInfo`.
- `MPI2_TOOLBOX_CLEAN_REQUEST` uses `Flags` bits to select flash/NVSRAM/SEEPROM/FW/BIOS/manufacturing/configuration regions to clean.
- `MPI2_TOOLBOX_MEM_MOVE_REQUEST`, `MPI2_TOOLBOX_DIAG_DATA_UPLOAD_REQUEST`, ISTWI requests, diagnostic CLI requests, and lane margining requests all carry SGLs for payload movement.
- `MPI2_TOOLBOX_ISTWI_READ_WRITE_REQUEST` selects a device index or v2.6 device-info addressing mode, action, transmit/receive lengths, and optional auto reserve/release behavior.
- `MPI2_TOOLBOX_BEACON_REQUEST` toggles beacon mode for a physical port.
- `MPI2_TOOLBOX_DIAGNOSTIC_CLI_REQUEST` and `MPI25_TOOLBOX_DIAGNOSTIC_CLI_REQUEST` carry a fixed-length CLI command buffer and SGL-backed response area.
- `MPI2_DIAG_BUFFER_POST_REQUEST` posts trace, snapshot, or extended diagnostic buffers by physical address, length, release flags, and product-specific data.
- `MPI2_DIAG_RELEASE_REQUEST` releases a previously posted diagnostic buffer type.

## Control Flow

Toolbox control flow is command-specific but uniform at the MPI layer: choose a tool ID, build the matching request structure, map any SGL-backed payload, submit the request, and inspect the corresponding reply status and returned length/count fields. Diagnostic buffer usage is a two-step lifecycle: post a host buffer with `MPI2_DIAG_BUFFER_POST_REQUEST`, let firmware write diagnostic data according to flags, then release it with `MPI2_DIAG_RELEASE_REQUEST`.

## Dependencies

The header depends on common MPI scalar aliases and SGE union definitions including `MPI2_SGE_SIMPLE_UNION`, `MPI2_MPI_SGE_IO_UNION`, and `MPI25_SGE_IO_UNION`. It references SGL flag definitions from `mpi2.h`. It also assumes common MPI function codes, IOC status values, and DMA mapping conventions are supplied by the driver and broader MPI headers.

## Integration Points

The toolbox messages integrate with management, firmware maintenance, and diagnostics paths rather than normal I/O. Clean and diagnostic CLI operations overlap with firmware image and configuration maintenance flows from `mpi2_ioc.h`. Diagnostic buffer post/release integrates with IOC capabilities for trace, snapshot, and extended buffers. ISTWI device addressing references manufacturing page information, and lane margining is tied to PCIe backend topology and link diagnostics.

## Risks

- Clean flags can erase persistent firmware, boot, manufacturing, or configuration regions; callers must gate these operations carefully.
- Diagnostic and CLI commands can expose product-specific or privileged firmware behavior, so input validation and authorization matter in user-facing paths.
- SGL length/count mismatches can produce truncated diagnostics or DMA errors.
- Lane margining is MPI v2.6-specific and uses shortened typedef names that differ from the internal struct tag, so consumers must use the published typedefs carefully.
- Posted diagnostic buffers are host memory exposed to firmware until released; failure to release or wrong flags can leak resources or lose diagnostic data.

## Test/Build Signals

Compile tests should ensure all SGE types resolve and the v2.0/v2.5 diagnostic CLI variants are selected correctly. Runtime signals include successful clean command rejection/acceptance according to policy, correct ISTWI transmit/receive counts, beacon state changes, diagnostic CLI returned lengths, lane margining returned data lengths, diagnostic buffer post transfer length, and release replies with successful IOC status. Stress tests should verify buffer post/release cleanup on error paths.
