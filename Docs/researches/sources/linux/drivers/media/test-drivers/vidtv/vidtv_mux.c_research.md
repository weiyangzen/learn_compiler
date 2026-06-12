# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_mux.c

## Purpose

This file implements vidtv's MPEG-TS mux worker. It manages per-PID continuity counters, periodic PCR and service-information emission, encoder polling, PES packetization, null padding, frontend statistics updates, and callback delivery of generated packets.

## Important APIs/Data Structures

- PID context helpers create, find, initialize, and destroy `struct vidtv_mux_pid_ctx` entries.
- `vidtv_mux_push_si()` writes PAT, PMT, SDT, NIT, and EIT packets from `m->si`.
- `vidtv_mux_push_pcr()` writes PCR-only packets for the configured PCR PID.
- `vidtv_mux_packetize_access_units()` converts encoder access units to PES/TS packets through `vidtv_pes_write_into()`.
- Public lifecycle APIs are `vidtv_mux_init()`, `vidtv_mux_destroy()`, `vidtv_mux_start_thread()`, and `vidtv_mux_stop_thread()`.
- `vidtv_mux_tick()` is the workqueue loop.

## Control Flow

- Initialization allocates the mux, buffer, network name, default channels if needed, SI tables, work item, and PID contexts.
- Starting sets `streaming`, records start jiffies, and schedules the worker.
- Each worker iteration updates the PCR clock, conditionally emits PCR and SI, polls all encoders, pads with null packets, invokes the packet callback, clears the buffer, updates frontend bit/error/block stats, and sleeps.
- Stopping clears `streaming` and cancels the work synchronously.
- Destroy stops streaming and releases PID contexts, SI tables, channels, network name, buffer, and mux object.

## Dependencies

- Linux jiffies, delay, math64, vmalloc, hashtable, allocation, and device logging APIs.
- Vidtv channel, common, encoder, PES, PSI, TS, and mux headers.
- DVB frontend property cache for statistics updates.

## Integration Points

- The bridge starts/stops the mux and receives TS packets through `on_new_packets_available_cb`.
- Channel initialization supplies encoders and PSI tables.
- PES/TS/PSI helpers produce protocol-compliant packet bytes into `m->mux_buf`.

## Risks

- `vidtv_mux_poll_encoders()` increments `mux_buf_offset` after `vidtv_mux_packetize_access_units()` already advances it internally, which is a sensitive area for offset/accounting review.
- Packet alignment is checked after each tick; misalignment indicates a protocol writer bug or offset accounting problem.
- The worker loop is controlled by a boolean and `cancel_work_sync`; teardown must always stop it before freeing mux state.
- Buffer overflow protection depends on lower-level bounded writes, but malformed/truncated packets can still be generated if the mux buffer is too small.

## Test/Build Signals

- Build signal is successful bridge-module linkage with all vidtv packet writers.
- Runtime signals include continuous TS packet callback delivery, valid continuity counters per PID, periodic PSI and PCR packets, frontend block/bit counters increasing, and no "Misaligned buffer" warnings.
