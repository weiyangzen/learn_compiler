# Research: sources/linux/drivers/media/usb/em28xx/em28xx-dvb.c

## Purpose

This file implements the em28xx digital TV extension. It binds supported Empia USB bridge board models to DVB frontends, tuners, SEC devices, GPIO setup sequences, USB transport-stream URBs, the DVB demux stack, and suspend/resume cleanup hooks.

## Important APIs/Data Structures

- `struct em28xx_dvb` owns up to two `dvb_frontend` pointers, feed reference counting, `dvb_adapter`, `dvb_demux`, `dmxdev`, hardware and memory demux frontends, `dvb_net`, DRX-K gate coordination, LNA GPIO state, and dynamically probed I2C client handles.
- `em28xx_dvb_urb_data_copy()` is the USB receive callback used by the em28xx core to push bulk or isochronous TS payloads into `dvb_dmx_swfilter()`.
- `em28xx_start_feed()` and `em28xx_stop_feed()` implement DVB demux feed reference counting and start/stop USB streaming on the first and last feed.
- `em28xx_register_dvb()` registers the adapter, frontend(s), demux, dmxdev, demux frontends, DVB network interface, and media graph.
- `em28xx_dvb_init()`, `em28xx_dvb_fini()`, `em28xx_dvb_suspend()`, and `em28xx_dvb_resume()` are exposed through an `em28xx_ops` extension named `dvb_ops`.

## Control Flow

Module initialization calls `em28xx_register_extension(&dvb_ops)`. For each compatible device, `em28xx_dvb_init()` skips audio-only and non-DVB boards, allocates `struct em28xx_dvb`, preallocates digital URBs for bulk or isochronous transfers, switches the bridge to digital mode, and selects a board-specific frontend/tuner attach path from the large `dev->model` switch.

Board setup may directly call `dvb_attach()` for legacy frontend/tuner pairs, call helper initializers such as `em28178_dvb_init_pctv_461e_vX()`, or use `dvb_module_probe()` for I2C module clients. After a valid `fe[0]` exists, callbacks are installed and `em28xx_register_dvb()` connects the frontend to the DVB core.

When userspace opens demux feeds, `em28xx_start_feed()` increments `nfeeds`; the first feed calls `em28xx_start_streaming()`, which selects the right endpoint/alternate setting, enters `EM28XX_DIGITAL_MODE`, and starts URBs with `em28xx_dvb_urb_data_copy()`. Stopping the last feed tears down URB submission through `em28xx_stop_urbs()`.

Finalization stops digital URBs, suppresses frontend sleep calls if the USB device was already disconnected, unregisters DVB core objects, releases probed I2C clients, frees `struct em28xx_dvb`, and drops the parent device reference.

## Dependencies

- Shared em28xx state, board IDs, USB helpers, GPIO helpers, and extension registration come from `em28xx.h`.
- DVB core interfaces include `dvb_adapter`, `dvb_frontend`, `dvb_demux`, `dmxdev`, `dvb_net`, `dvb_register_frontend()`, and `dvb_dmx_swfilter()`.
- The file depends on many demodulator/tuner driver headers such as `lgdt330x.h`, `drxk.h`, `cxd2820r.h`, `si2168.h`, `m88ds3103.h`, and tuner helpers such as `tda18271.h`, `xc2028.h`, and `simple_tuner_attach()`.
- USB transfer setup and mode switching are delegated to shared em28xx core helpers declared in `em28xx.h`.

## Integration Points

- Registers as the `EM28XX_DVB` extension with the em28xx extension framework.
- Consumes the I2C adapters stored in `dev->i2c_adap[]`, usually `dev->def_i2c_bus`, to bind frontend and tuner devices.
- Supplies `ts_bus_ctrl` so DVB frontends can request `EM28XX_DIGITAL_MODE` while tuning or streaming.
- Creates media-controller DVB graph nodes when the media controller configuration is enabled.
- Provides `dev->em28xx_set_analog_freq` for selected hybrid boards that tune analog frequency through a DVB tuner operation.

## Risks

- The board-model switch is very broad; a wrong model mapping can attach the wrong demodulator, leak a partially created frontend, or leave GPIO/clock state inconsistent.
- Feed counting is serialized by `dvb->lock`; regressions there can double-start URBs or stop streaming while a demux feed is still active.
- Error unwinding in `em28xx_register_dvb()` and in board-specific init helpers must release frontends, demux objects, media graph state, and dynamic I2C clients in the right order.
- Disconnect handling is special because frontend sleep callbacks must not touch a removed USB device.
- Dual-transport-stream and secondary frontend boards add extra ordering hazards around `fe[1]`, `dont_attach_fe1`, and TS endpoint selection.

## Test/Build Signals

- Build coverage requires the em28xx DVB module and all selected frontend/tuner symbols to resolve.
- Runtime success is visible through "DVB extension successfully initialized" and creation of DVB adapter/frontend/demux devices.
- Streaming can be validated by opening a DVB demux feed and confirming URB payloads reach `dvb_dmx_swfilter()` without URB status errors.
- Suspend/resume paths should log frontend suspend/resume results and continue tuning/streaming after resume.
- Failure signals include "frontend initialization failed", adapter/frontend/demux registration errors, I2C module probe failures, and USB status diagnostics from `print_err_status()`.
