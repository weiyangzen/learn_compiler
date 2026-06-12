# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_bridge.c

## Purpose

This file implements the vidtv platform bridge module. It registers a virtual DVB adapter, creates virtual I2C tuner/demod clients, initializes demux/dmxdev/media-controller plumbing, starts and stops the mux on feed activity, and injects generated TS packets into the DVB software demux.

## Important APIs/Data Structures

- Module parameters configure TS-lock probabilities, mock power/tune delay, valid DVB-T/C/S frequencies, max frequency shift, SI/PCR periods, mux rate, PCR PID, mux buffer packet count, and adapter numbers.
- `struct vidtv_dvb` from `vidtv_bridge.h` is the central bridge state.
- `vidtv_i2c_algorithm` provides a minimal I2C adapter that returns frontend pointers for virtual clients.
- DVB callbacks include `vidtv_start_feed()` and `vidtv_stop_feed()`.
- Platform lifecycle is `vidtv_bridge_probe()`, `vidtv_bridge_remove()`, `vidtv_bridge_init()`, and `vidtv_bridge_exit()`.

## Control Flow

- Module init registers a platform driver and platform device named `vidtv`.
- Probe allocates bridge state, optionally initializes media-controller state, registers the DVB adapter and I2C adapter, probes demod/tuner clients, wires frontend/tuner ops, initializes demux/dmxdev, connects frontend, and initializes the mux.
- Starting a demux feed increments `nfeeds`; the first feed checks demod lock and starts mux streaming.
- The mux callback `vidtv_bridge_on_new_pkts_avail()` forwards generated packets to `dvb_dmx_swfilter_packets()`.
- Stopping feeds decrements `nfeeds`; when it reaches zero, mux streaming stops.
- Remove unwinds streaming, mux, demux, frontend, I2C clients/adapters, DVB adapter, and media device registration.

## Dependencies

- Linux platform device, I2C, mutex, workqueue/time, module parameter, and device logging APIs.
- DVB core adapter, frontend, demux, dmxdev, and media-device APIs.
- Vidtv internal demod, tuner, mux, TS, and common helper headers.

## Integration Points

- User-visible integration is through the registered DVB adapter/frontend/demux.
- The virtual demod and tuner modules are bound as I2C clients with platform data supplied by the bridge.
- `vidtv_mux` produces MPEG-TS packets; the bridge injects them into the DVB demux.
- Module aliases `vidtv` and `dvb_vidtv` support module loading.

## Risks

- Probe has many staged resources; error unwinds must match the successful initialization order.
- Feed start/stop is serialized by `feed_lock`, but mux work also runs asynchronously and must be stopped before teardown.
- Module parameters can create unrealistic mux sizes/rates or lock probabilities; bounds checks in buffer-size calculation are important.
- The bridge assumes one frontend; multi-frontend support would affect arrays, mux ownership, and demux frontend wiring.

## Test/Build Signals

- Build signal is a linked `dvb-vidtv-bridge` module with demux, mux, PSI/TS/PES, channel, and encoder helpers.
- Runtime load should register a DVB adapter and virtual frontend, then create demux device nodes.
- Functional signals are successful tuning to configured valid frequencies, feed start causing mux work to run, packet delivery through `dvb_dmx_swfilter_packets()`, and clean module unload while streaming and idle.
