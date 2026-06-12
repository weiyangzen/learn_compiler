# Research: sources/linux/drivers/media/pci/ngene/ngene-dvb.c

## Purpose
This file implements nGene DVB transport-stream data exchange, CI userspace read/write file operations, demux feed start/stop callbacks, and helper initialization for DVB demux and dmxdev objects.

## Important APIs/Data Structures
- `ngene_dvbdev_ci` describes the DVB CA/SEC-style character device used for CI TS input/output.
- `tsin_exchange()` consumes input DMA buffers and feeds DVB demux or CI ring buffers.
- `tsout_exchange()` fills output DMA buffers from the TS output ring buffer or filler packets.
- `ngene_start_feed()` and `ngene_stop_feed()` manage per-channel user counts and stream transfer state.
- `my_dvb_dmx_ts_card_init()` and `my_dvb_dmxdev_ts_card_init()` configure DVB demux devices.

## Control Flow
CI file operations use `dvb_ringbuffer` queues: writes wait for TS output space and reads wait for TS input data. Input exchange optionally byte-swaps 32-bit data, applies CI TS offset correction for channel 2, strips filler packets, and either writes to the CI ring buffer or calls `dvb_dmx_swfilter()`. Output exchange drains whole TS packets from the output ring and pads missing data with filler packets. Starting the first demux feed calls `set_transfer(chan, 1)`, and stopping the last feed calls `set_transfer(chan, 0)` unless a command-timeout workaround says otherwise.

## Dependencies
The file depends on DVB demux, dmxdev, DVB device file operations, poll support, ring buffers, and internal nGene channel/device structures from `ngene.h`.

## Integration Points
`ngene-core.c` assigns `tsin_exchange()` and `tsout_exchange()` as per-channel buffer callbacks when streams start. It also registers `ngene_dvbdev_ci` for CI-capable TS output channels and calls the demux helper functions from `init_channel()`.

## Risks
CI offset repair relies on filler packet patterns and can discard or realign data incorrectly if the stream lacks expected filler packets. `ts_write()` returns zero on interrupted wait instead of a negative error. Demux init helpers overwrite `ret` successively in callers, so intermediate failures must be handled carefully by users.

## Test/Build Signals
Build requires DVB demux/ringbuffer support. Runtime signals include successful CI device registration, readable/writable poll behavior, feed counts triggering transfer start/stop, and optional `tsin_offset shift` logs when CI alignment repair activates.
