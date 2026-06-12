# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-dummy-fe.c

## Purpose
This file implements a dummy DVB-C frontend used by DDBridge when the `dummy_tuner` module parameter asks core code to expose a tuner without real demodulator hardware. It gives the DVB core a valid `struct dvb_frontend` that always appears locked.

## Important APIs/Data Structures
`struct ddbridge_dummy_fe_state` embeds `struct dvb_frontend`. `ddbridge_dummy_fe_qam_attach()` allocates the state, copies `ddbridge_dummy_fe_qam_ops`, assigns `demodulator_priv`, and is exported with `EXPORT_SYMBOL_GPL`. Frontend callbacks implement `read_status`, `read_ber`, `read_signal_strength`, `read_snr`, `read_ucblocks`, `get_frontend`, `set_frontend`, `sleep`, `init`, and `release`.

## Control Flow
Attach allocates state and copies a static DVB-C Annex A ops table. `read_status` returns all core lock bits. Metric callbacks return zero values. `set_frontend` delegates to tuner `set_params` if present and closes the I2C gate afterward. Release frees the state.

## Dependencies
The file uses Linux module/slab helpers and the DVB frontend API. It is consumed by `ddbridge-core.c` through `dvb_attach(ddbridge_dummy_fe_qam_attach)` when a dummy port is selected.

## Integration Points
The ops table advertises DVB-C frequency range, symbol rate range, QAM capabilities, FEC auto, and inversion auto. Core DDBridge code registers the returned frontend with a DVB adapter just like a real demodulator.

## Risks
Because status always reports lock and signal metrics are fake, this frontend is only appropriate for testing or loop scenarios. Any userspace that expects real tuning feedback will get misleading lock and metric data. `set_frontend` assumes tuner ops may exist even though the demod is dummy.

## Test/Build Signals
Build succeeds when DVB frontend headers and DDBridge core are enabled. Runtime validation is seeing a dummy DVB-C frontend register and report lock through standard DVB frontend ioctls.
