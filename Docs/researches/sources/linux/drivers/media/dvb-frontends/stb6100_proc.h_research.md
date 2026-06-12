# Research: sources/linux/drivers/media/dvb-frontends/stb6100_proc.h

## Purpose
`stb6100_proc.h` is a wrapper header for STB6100 tuner operations where the demodulator's I2C repeater/gate must be opened before tuner access and closed afterward. It mirrors the cache-preserving frequency and bandwidth helpers from `stb6100_cfg.h` with additional gate control.

## Important APIs/Data Structures
- `stb6100_get_freq()` opens `frontend_ops->i2c_gate_ctrl(fe, 1)` if available, calls `tuner_ops->get_frequency()`, then closes the gate.
- `stb6100_set_freq()` sets `dtv_property_cache.frequency`, temporarily clears `bandwidth_hz`, and calls `tuner_ops->set_params()` inside an optional I2C gate window.
- `stb6100_get_bandw()` and `stb6100_set_bandw()` perform equivalent operations for bandwidth.
- Uses `struct dvb_frontend_ops`, `struct dvb_tuner_ops`, and `struct dtv_frontend_properties`.

## Control Flow
The getters and setters first discover frontend and tuner operation tables. When the relevant tuner callback exists, they enable the I2C gate, execute the tuner callback, handle negative errors, and then disable the gate. The setters suppress the property-cache field that should not be altered during `set_params()` and restore it after a successful callback return.

## Dependencies
- Includes DVB frontend headers only.
- Depends on the demodulator implementing `.i2c_gate_ctrl` when the tuner is behind a demodulator repeater.
- Depends on a tuner driver such as `stb6100.c` having populated `fe->ops.tuner_ops`.

## Integration Points
- Included by demodulator or board-specific code that wants named STB6100 helper callbacks with I2C-gate handling.
- Bridges demodulator gate control and generic tuner ops without direct STB6100 register access.
- Complements `stb6100_cfg.h`, which is the non-gated variant.

## Risks
- If the tuner callback fails, the functions return immediately before closing the I2C gate, leaving the repeater enabled.
- Like `stb6100_cfg.h`, setters may leave the requested property-cache value changed even when hardware programming fails.
- If no tuner callback exists, setters return success after cache mutation.
- Gate control return values are ignored, so failed gate open/close operations are not reported.
- There is no serialization around property-cache mutation or gate state.

## Test/Build Signals
- Compile coverage comes from any frontend source including this header; no standalone object is built.
- Fake frontend tests should verify gate open/close ordering, especially the current missing close-on-error behavior.
- Hardware validation should include repeated frequency and bandwidth changes through a demodulator I2C repeater and check that later I2C transactions are not affected by gate state.
