# Research: sources/linux/drivers/media/common/siano/smsdvb-main.c

## Purpose
`smsdvb-main.c` adapts Siano core devices to the Linux DVB subsystem. It registers DVB adapters, demuxes, dmxdevs, and frontends on Siano hotplug, sends tune/statistics/PID-filter requests through the core client API, consumes firmware responses, updates DVB frontend caches, and forwards transport stream packets to the software demux.

## Important APIs/Data Structures
The central structure is `smsdvb_client_t` from `smsdvb.h`, which aggregates the core client, DVB adapter/demux/dmxdev/frontend, tune and stats completions, status counters, feed state, and debugfs hooks. Static frontend operations are collected in `smsdvb_fe_ops`. Important functions include `smsdvb_hotplug()`, `smsdvb_onresponse()`, `smsdvb_start_feed()`, `smsdvb_stop_feed()`, `smsdvb_set_frontend()`, `smsdvb_read_status()`, `smsdvb_send_statistics_request()`, and update helpers for DVB, ISDB-T, ISDB-T extended, and per-slice statistics.

## Control Flow
Module init registers debugfs support and then registers `smsdvb_hotplug()` with the core. On arrival, the hotplug path allocates a client, registers DVB adapter/demux/dmxdev/frontend, registers a Siano client for `MSG_SMS_DVBT_BDA_DATA`, links the client globally, initializes board power/setup, creates debugfs, and creates the media graph. Tuning resets status and selects DVB-T or ISDB-T request construction based on core mode; each request waits on `tune_done`. Statistics reads throttle requests to at most one per 100 ms, send the appropriate stats request, and wait on `stats_done`. Incoming responses update frontend status/counters, complete pending operations, feed TS data to `dvb_dmx_swfilter()` when feeds are active and tuning succeeded, and notify board events for lock/unlock and multiplex quality.

## Dependencies
The file depends on Linux module/slab/init and DVB core headers for adapter, demux, dmxdev, and frontend APIs. It includes `smscoreapi.h` for SMS protocol ids and core client calls, `sms-cards.h` for board power/LNA/LED/event helpers, and `smsdvb.h` for client and debugfs types. Media-controller integration is delegated through DVB helper calls when available.

## Integration Points
This is the bridge between Siano firmware messages and userspace DVB devices. It registers as a core hotplug consumer, uses `smsclient_sendrequest()` for all firmware commands, receives buffers from `smscore_onresponse()`, and returns them through `smscore_putbuffer()`. Board integration controls power, LNA retry logic, LEDs, and event notifications. Debugfs integration installs statistics printer callbacks, and media-controller integration registers the graph after frontend creation.

## Risks
Tune/statistics completions are per client and can race with overlapping frontend calls. Feed user count is incremented/decremented without an explicit local lock in the start/stop callbacks. Status and stats counters are updated from response context and read from frontend callbacks, so assumptions about DVB core serialization matter. LNA retry logic changes hardware state during tuning and depends on board helpers returning meaningful errors. The code carries legacy DVBv3 read methods and newer property-cache statistics, so regressions can affect old and new userspace paths differently.

## Test/Build Signals
Build signals are successful module compilation with DVB core, Siano core, and optional media-controller/debugfs configs. Runtime signals include DVB adapter/frontend registration on Siano arrival, successful tune requests for DVB-T and ISDB-T modes, PID filter add/remove messages when demux feeds start/stop, transport packets reaching the demux only after lock, frontend status/statistics changing after firmware responses, and clean adapter/frontend/demux cleanup on unplug or module exit.
