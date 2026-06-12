# Research: sources/linux/drivers/media/usb/dvb-usb/cinergyT2-fe.c

## Purpose
This file implements the frontend operations for the TerraTec/qanu Cinergy T2 DVB-T receiver. It translates DVB frontend parameters into the device endpoint-1 protocol, reads tuner status/statistics, and exposes a `dvb_frontend` to the DVB core.

## Important APIs/data structures
- `compute_tps()` packs DVB-T modulation, hierarchy, guard interval, transmission mode, and HP/LP FEC settings into a 16-bit TPS field.
- `struct cinergyt2_fe_state` stores the frontend object, backing `dvb_usb_device`, a private 64-byte command buffer, a mutex, and the last `dvbt_get_status_msg`.
- `cinergyt2_fe_read_status()` sends `CINERGYT2_EP1_GET_TUNER_STATUS`, caches the packed status response, and maps gain/lock bits to `enum fe_status`.
- `cinergyt2_fe_set_frontend()` builds `struct dvbt_set_parameters_msg` with frequency in kHz, bandwidth in MHz, TPS, and flags, then sends it to the device.
- `cinergyt2_fe_ops` defines DVB-T capabilities and callbacks.
- `cinergyt2_fe_attach()` allocates/initializes frontend state and returns the frontend pointer.

## Control flow
The core driver calls `cinergyt2_fe_attach()` during adapter setup. Tuning flows through `set_frontend`: the requested DVB parameters are converted to device protocol fields, serialized under the frontend-local mutex, and sent by `dvb_usb_generic_rw()`. Status reads also use the local mutex, cache the device response, and derive signal/lock flags. BER, uncorrected blocks, signal strength, and SNR reads return fields from the last cached status message. Tune settings request an 800 ms minimum delay.

## Dependencies
The file depends on `cinergyT2.h` for protocol commands and packed status/parameter structures. It uses DVB frontend property enums, little-endian conversion helpers, `dvb_usb_generic_rw()`, mutexes, and kernel allocation/free helpers.

## Integration points
It integrates with `cinergyT2-core.c` through `cinergyt2_fe_attach()`, with the device firmware through endpoint-1 command messages, and with the DVB frontend framework through `dvb_frontend_ops`. Its cached status structure is the source for all read-stat callbacks after a status poll.

## Risks
- BER/SNR/signal reads use cached status and do not trigger fresh hardware reads themselves; callers need recent `read_status()` activity for current data.
- `compute_tps()` defaults unsupported or automatic values to zero-coded TPS fields, which may hide invalid parameter requests.
- `read_status()` clears `FE_HAS_LOCK` unless carrier, Viterbi, and sync are all present; this is deliberate but depends on firmware lock-bit semantics.
- The packed protocol structures must stay byte-exact with firmware expectations.

## Test/build signals
Build signals include successful linkage from `cinergyT2-core.c`. Runtime signals are successful `SET_TUNER_PARAMETERS` replies, `GET_TUNER_STATUS` responses matching `sizeof(struct dvbt_get_status_msg)`, realistic strength/SNR values from cached status, and `FE_HAS_LOCK` after tuning to a valid DVB-T multiplex.
