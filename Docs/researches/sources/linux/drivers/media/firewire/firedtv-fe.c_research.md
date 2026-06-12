# Research: sources/linux/drivers/media/firewire/firedtv-fe.c

## Purpose
Initializes FireDTV DVB frontend operations and maps generic frontend callbacks to AV/C commands and FireWire stream setup.

## Important APIs/Data Structures
- `fdtv_frontend_init(struct firedtv *fdtv, const char *name)` fills `fdtv->fe.ops`, frontend info, delivery systems, and `sec_priv`.
- Frontend callbacks include init/sleep, set_frontend, status/BER/strength/SNR readers, DiSEqC master command, tone, and voltage.
- Model-specific frontend capabilities are selected from `fdtv->type`.

## Control Flow
Frontend init sets common callbacks, switches on model type to populate delivery systems, frequency ranges, symbol-rate limits, and capability flags, then links the frontend to the adapter and `firedtv` state. Runtime `.init` chooses an isochronous channel, establishes a CMP point-to-point connection, and starts ISO receive. `.sleep` stops ISO and breaks CMP. `.set_frontend` calls `avc_tuner_dsd()`.

## Dependencies
Depends on DVB frontend types, AV/C helpers, CMP helpers, ISO start/stop functions, and shared FireDTV state.

## Integration Points
Called during `fdtv_dvb_register()` before `dvb_register_frontend()`. It bridges DVB frontend operations to AV/C tuning and FireWire stream transport.

## Risks
The ISO channel is chosen from `adapter.num` with a FIXME about allocating a free channel at IRM. `read_status()` maps any non-`no_rf` status to full lock. Uncorrected block reads are unsupported.

## Test/Build Signals
Runtime tests should validate model-specific frontend info for DVB-S, DVB-S2, DVB-C, and DVB-T, successful CMP/ISO start on init, cleanup on sleep, DiSEqC command routing, voltage/tone caching, and frontend metric reads from tuner status.
