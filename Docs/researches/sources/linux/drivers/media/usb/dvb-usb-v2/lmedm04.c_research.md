# Research: sources/linux/drivers/media/usb/dvb-usb-v2/lmedm04.c

## Purpose
This file implements the DVB USB v2 driver for Leaguerme LME2510/LME2510C based DM04/QQBOX DVB-S USB devices. It handles firmware selection/download, device warm/cold detection, frontend and tuner probing for several board variants, USB control messaging, I2C bridging, PID filtering, streaming control, LNB voltage/power control, interrupt URB processing for remote-control and signal data, and USB driver registration.

## Important APIs/Data Structures
The central private state is `struct lme2510_state`, storing firmware/tuner selection, I2C gate bytes, stream and PID state, interrupt URB buffers, cached signal metrics, and saved frontend operation pointers. Key APIs include `lme2510_usb_talk()`, `lme2510_i2c_xfer()`, `dm04_lme2510_frontend_attach()`, `dm04_lme2510_tuner()`, `lme2510_download_firmware()`, `lme2510_identify_state()`, and `lme2510_int_response()`. `lme2510_props` binds those callbacks into `struct dvb_usb_device_properties`.

## Control Flow
Probe is delegated to `dvb_usbv2_probe()` through `lme2510_driver`. Identification resets the USB configuration, selects interface 1, reads firmware status, and either returns `COLD` with a selected firmware name or `WARM`. After firmware download and reconnect, frontend attach probes TDA10086, STV0299, STV0288, or M88RS2000 paths, possibly triggering a cold firmware switch if the detected hardware and loaded firmware disagree. Tuner attach binds the matching tuner and starts an interrupt URB. Streaming is effectively started when frontend lock is detected and `lme2510_stream_restart()` is issued.

## Dependencies
The file depends on DVB USB v2 core, Linux USB/I2C/RC APIs, firmware loading, and frontend/tuner modules including `tda10086`, `tda826x`, `stv0288`, `ix2505v`, `stv0299`, `dvb-pll`, `m88rs2000`, and `ts2020`. It includes command constants and STV0288 initialization data from `lmedm04.h`.

## Integration Points
Integration happens through DVB USB v2 callbacks, the I2C adapter algorithm `lme2510_i2c_algo`, frontend operation wrapping for status/statistics/voltage, RC core via NEC32 scancodes, and USB IDs for product IDs `0x1122`, `0x1120`, and `0x22f0`. `MODULE_FIRMWARE()` advertises all supported firmware files.

## Risks
The static I2C buffers in `lme2510_i2c_xfer()` are protected by `i2c_mutex`, so callers must preserve locking assumptions. Firmware auto-switching can force cold reset and detach flow, making probe behavior sensitive to firmware availability. Interrupt URB resubmission is continuous and must be killed on exit. Signal statistics are derived from interrupt packets and can go stale, especially for RS2000 where timeout logic clears lock.

## Test/Build Signals
Build coverage requires the DVB USB v2 core and the selected frontend/tuner modules to be enabled. Useful runtime signals are firmware status logs, "Found Frontend"/"Found tuner" messages, interrupt-service start/stop logs, PID filter behavior, RC key events, lock acquisition, and successful transport stream delivery from endpoint `0x86` or `0x08`.
