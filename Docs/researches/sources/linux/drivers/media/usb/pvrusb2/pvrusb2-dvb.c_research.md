# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-dvb.c

## Purpose
Implements the DVB API bridge for PVRUSB2 hybrid devices. It registers DVB adapter/demux/net/frontend objects, attaches device-specific frontends/tuners, and feeds transport-stream data from the shared PVRUSB2 stream into the DVB demux.

## Important APIs/Data Structures
- `struct pvr2_dvb_adapter` owns a PVRUSB2 channel, DVB adapter, demux/dmxdev/net, up to two frontends, I2C client handles, feed state, worker thread, and buffer storage.
- `pvr2_dvb_create()` is the entry point.
- Feed callbacks are `pvr2_dvb_start_feed()` and `pvr2_dvb_stop_feed()`.
- `pvr2_dvb_stream_do_start()` claims the video stream, allocates buffers, starts hardware streaming, queues buffers, and starts the feed thread.

## Control Flow
Creation initializes a context channel, registers DVB core objects, and attaches/registers frontends through descriptor-provided callbacks. When demux feeds start, the adapter claims the DTV input and shared stream, allocates buffers, enables streaming, and launches a kthread. The feed thread waits for ready PVRUSB2 buffers and passes payloads to `dvb_dmx_swfilter()`. When feedcount drops to zero or disconnect is detected, stream resources and DVB frontends are released.

## Dependencies
Uses DVB core/demux/net/frontend APIs, PVRUSB2 context/channel/stream/hardware APIs, kthreads/freezer support, and device descriptors from `pvrusb2-devattr.c`.

## Integration Points
Created from the PVRUSB2 setup path when `hdw_desc->dvb_props` is present. Input arbitration uses `pvr2_channel_limit_inputs()` to reserve/release DTV.

## Risks
Several failure paths in stream start allocate buffers or claim streams before later errors; cleanup relies on `pvr2_dvb_stream_end()`. Dual-frontend/tuner sharing is delicate. The create failure path returns `NULL` without freeing `adap` after `fail1`, which merits review in this copied source.

## Test/Build Signals
DVB-enabled builds should resolve all frontend/tuner symbols. Runtime tests include frontend registration, starting/stopping demux feeds, feedcount transitions, disconnect cleanup, dual frontend registration where applicable, and TS data reaching the demux.
