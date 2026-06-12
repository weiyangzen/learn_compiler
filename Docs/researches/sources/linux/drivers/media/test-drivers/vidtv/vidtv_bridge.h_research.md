# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_bridge.h

## Purpose

This header defines the bridge-level state for the vidtv virtual DVB adapter. It centralizes the DVB adapter, frontend, demux, I2C, media-controller, feed, and mux objects used by `vidtv_bridge.c`.

## Important APIs/Data Structures

- `NUM_FE` fixes the current implementation at one frontend.
- `VIDTV_PDEV_NAME` names the platform device as `"vidtv"`.
- `struct vidtv_dvb` stores the platform device, `dvb_frontend`, `dvb_adapter`, `dvb_demux`, `dmxdev`, demux frontend, I2C adapter/clients, active feed count, feed mutex, streaming flag, mux pointer, and optional `media_device`.

## Control Flow

- `vidtv_bridge.c` allocates `struct vidtv_dvb` during platform probe and fills it while registering the adapter, I2C bus, demod, tuner, demux, and mux.
- Feed start/stop paths use `nfeeds`, `feed_lock`, `streaming`, and `mux` to start or stop generated TS delivery.
- Remove paths unwind the resources stored in this structure.

## Dependencies

- Linux I2C and platform-device APIs.
- DVB demux, dmxdev, frontend, adapter, and optional media-controller structures.
- `vidtv_mux.h` for the mux pointer.

## Integration Points

- Included by `vidtv_bridge.c`.
- The structure connects the virtual I2C demod/tuner modules to the DVB core and the mux-generated transport stream.
- Optional media-controller fields integrate with `CONFIG_MEDIA_CONTROLLER_DVB`.

## Risks

- The fixed `NUM_FE` value is reflected throughout array sizes and comments; increasing frontend count requires auditing bridge streaming and probe logic.
- Lifetime ownership is spread across DVB, I2C, mux, and media-controller subsystems, so remove/error paths must keep this structure consistent.
- The file ends with a comment typo in the include guard marker, but the actual guard macro is correct.

## Test/Build Signals

- Compile signal is clean inclusion by `vidtv_bridge.c` with DVB and I2C headers available.
- Runtime signal is successful registration of one virtual DVB frontend and demux through a single `struct vidtv_dvb` instance.
