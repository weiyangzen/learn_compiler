# Research: sources/linux/drivers/media/usb/au0828/au0828-dvb.c

## Purpose
This file implements AU0828 digital TV support: frontend/tuner attachment, DVB adapter/demux/net registration, USB bulk transport streaming, stream restart handling, and DVB suspend/resume.

## Important APIs/data structures
Important state is `struct au0828_dvb` inside `struct au0828_dev`. Key functions include `au0828_dvb_register()`, internal `dvb_register()`, `au0828_dvb_unregister()`, `au0828_dvb_start_feed()`, `au0828_dvb_stop_feed()`, `start_urb_transfer()`, `stop_urb_transfer()`, `urb_completion()`, `au0828_restart_dvb_streaming()`, and `au0828_set_frontend()`.

## Control flow
Board-specific attach logic creates an AU8522 frontend plus the matching tuner. DVB registration creates adapter, frontend, demux, dmxdev, frontends, DVB net, and media graph. Feed start begins bridge transport and submits bulk URBs on endpoint `0x83`. URB completion validates TS sync byte `0x47`, feeds packets to `dvb_dmx_swfilter_packets()`, and resubmits. Misaligned packets or no data schedule a restart that stops and restarts transport and URBs.

## Dependencies
The file depends on DVB core/demux/net, AU8522, XC5000, MXL5007T, TDA18271, USB bulk URBs, timers, and workqueues.

## Integration points
`au0828-core.c` calls register/unregister/suspend/resume. `au0828-cards.c` provides board IDs and tuner callback. Media-controller integration uses `dvb_create_media_graph()` when available.

## Risks
The restart work races with tuning and feed stop unless locks and `cancel_work_sync()` remain in the right order. The packet sync-byte check assumes complete TS packet alignment in URB buffers. Optional preallocated buffers change ownership and free paths.

## Test/build signals
Runtime signals include frontend attach success, DVB adapter/frontend nodes, demux feed start/stop counts, TS delivery without repeated restart logs, and suspend/resume restoring streaming when needed.
