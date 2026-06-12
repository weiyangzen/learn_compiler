# Research: sources/linux/drivers/media/firewire/firedtv-fw.c

## Purpose
Implements the FireWire backend for FireDTV: low-level transactions, isochronous MPEG-TS reception, FCP response handling, device probe/update/remove, and module registration.

## Important APIs/Data Structures
- `node_req()`, `fdtv_read()`, `fdtv_write()`, and `fdtv_lock()` wrap FireWire transactions.
- `struct fdtv_ir_context` owns the ISO context, DMA buffer, packet indices, and page pointers.
- `handle_iso()` strips headers and forwards MPEG-TS packets to `dvb_dmx_swfilter_packets()`.
- `fdtv_id_table` matches Digital Everywhere FireDTV/FloppyDTV units.

## Control Flow
Module init registers the FCP response address handler and FireWire driver. Probe allocates `struct firedtv`, initializes locks/work, identifies model name, registers RC, adds the node to the global list, identifies subunit, registers DVB, and registers remote control notifications. FCP responses are matched against the node list and forwarded to `avc_recv()`. ISO start allocates a receive context and queues packets; callbacks requeue buffers.

## Dependencies
Depends on Linux FireWire core, FireWire constants, DMA ISO buffers, DVB demux, spinlocks, mutexes, waitqueues, workqueues, and all higher-level firedtv registration helpers.

## Integration Points
This is the hardware entry point that creates the shared `firedtv` object consumed by all other FireDTV files. It feeds transport stream packets into the DVB demux and AV/C responses into the protocol layer.

## Risks
The global node list is used by asynchronous FCP callbacks and must stay synchronized with probe/remove. `fdtv_stop_iso()` assumes `ir_context` is valid. Model matching is string-based after ID-table match. Resource cleanup must mirror partial probe failures.

## Test/Build Signals
Build with `CONFIG_DVB_FIREDTV`. Runtime tests should cover supported device IDs, model string detection, FCP response routing, ISO start/stop under tune/sleep, bus update reconnection, probe failure unwind, and module exit removing handlers.
