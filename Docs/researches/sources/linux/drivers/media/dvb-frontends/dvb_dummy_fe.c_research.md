# Research: sources/linux/drivers/media/dvb-frontends/dvb_dummy_fe.c

## Purpose
`dvb_dummy_fe.c` implements fake DVB-T, DVB-C, and DVB-S frontends. It is useful for board glue or test configurations that need a frontend object but either do not have a real demodulator or only need tuner/SEC plumbing.

## Important APIs/Data Structures
`struct dvb_dummy_fe_state` contains only an embedded `struct dvb_frontend`. Public attach functions are `dvb_dummy_fe_ofdm_attach()`, `dvb_dummy_fe_qpsk_attach()`, and `dvb_dummy_fe_qam_attach()`. Three `dvb_frontend_ops` tables advertise `SYS_DVBT`, `SYS_DVBS`, and `SYS_DVBC_ANNEX_A` capabilities respectively.

## Control Flow
Each attach function allocates state, copies the matching ops table into `state->frontend.ops`, stores state in `demodulator_priv`, and returns the embedded frontend. Reads report ideal or empty values: status always returns full lock, BER/SNR/signal/uncorrected blocks return zero. `set_frontend()` delegates to an attached tuner via `fe->ops.tuner_ops.set_params()` and then closes the I2C gate when available. DVB-S SEC callbacks for tone and voltage are no-ops. Release frees the state.

## Dependencies
The file depends on module/slab/string support and DVB frontend APIs. It does not talk to hardware directly, except indirectly through optional tuner operations on the same frontend.

## Integration Points
Drivers can attach a dummy frontend first and then attach tuner or SEC helpers onto it. The QPSK ops include `set_voltage` and `set_tone`, allowing satellite board code to satisfy frontend method requirements even when no demodulator exists.

## Risks
Because `read_status()` always reports full lock, userspace can mistake a dummy frontend for a working demodulator. Metric reads returning zero may also be interpreted as perfect BER but no signal strength. `set_frontend()` ignores the tuner return code, so tuner failures are hidden.

## Test/Build Signals
Build is controlled by `CONFIG_DVB_DUMMY_FE`; attach symbols are exported with `EXPORT_SYMBOL`. Smoke tests should confirm all three attach functions return non-null when enabled, advertise the expected delivery systems, invoke a mock tuner from `set_frontend()`, and free cleanly through `.release`.
