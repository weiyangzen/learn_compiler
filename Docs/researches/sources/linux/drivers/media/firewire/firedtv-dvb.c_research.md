# Research: sources/linux/drivers/media/firewire/firedtv-dvb.c

## Purpose
Registers FireDTV with the DVB core and implements demux feed start/stop callbacks that program hardware PID filters or request the full transport stream.

## Important APIs/Data Structures
- `fdtv_dvb_register()` initializes `dvb_adapter`, `dvb_demux`, `dmxdev`, `dmx_frontend`, `dvb_net`, frontend, and CA device.
- `fdtv_dvb_unregister()` tears those registrations down.
- `fdtv_start_feed()` and `fdtv_stop_feed()` manage up to 16 channel/PID slots.
- `channel_active` and `channel_pid[16]` in `struct firedtv` are the PID filter state.

## Control Flow
Registration builds the DVB stack in stages with cleanup labels for failures. Starting a feed validates type/PES, allocates a free slot under `demux_mutex`, records the PID, then calls `avc_tuner_get_ts()` for PID 8192 or `avc_tuner_set_pids()` for filtered PIDs. Stopping a feed handles DVB decoder bookkeeping, frees the slot, recollects active PIDs, and updates hardware filters.

## Dependencies
Depends on DVB core, demux, dmxdev, DVB net, frontend init, CA registration, AV/C tuner helpers, mutexes, and bit operations.

## Integration Points
Called from FireWire probe/remove. The demux callbacks are invoked by DVB userspace feed operations, while incoming isochronous TS packets are later pushed into the same demux by `firedtv-fw.c`.

## Risks
Only 16 filters are supported; overflow returns `-EBUSY`. Error paths deallocate slots but rely on hardware filter updates succeeding. Full TS PID 8192 changes command type and may interact differently with active PID state.

## Test/Build Signals
Build with `CONFIG_DVB_FIREDTV`. Runtime tests should register/unregister cleanly, start/stop TS and section feeds, handle invalid feed types/PES values, fill all 16 slots, request full TS, and verify hardware PID command updates.
