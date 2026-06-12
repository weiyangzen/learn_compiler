# Research: sources/linux/drivers/media/dvb-frontends/tda8261_cfg.h

## Purpose
`tda8261_cfg.h` provides small wrapper helpers that delegate TDA8261-style get/set frequency and get bandwidth calls through a frontend's installed tuner ops.

## Important APIs and Data Structures
The file defines static helpers `tda8261_get_frequency()`, `tda8261_set_frequency()`, and `tda8261_get_bandwidth()`. They operate on `struct dvb_frontend`, `struct dvb_frontend_ops`, and `struct dvb_tuner_ops`.

## Control Flow
`tda8261_get_frequency()` calls `fe->ops.tuner_ops.get_frequency()` if present and logs errors. `tda8261_set_frequency()` calls `set_params()` rather than directly using its `frequency` argument, relying on `dtv_property_cache.frequency`. `tda8261_get_bandwidth()` returns a fixed 40 MHz placeholder.

## Dependencies
The header assumes DVB frontend types and logging helpers are available from the including file. It does not include guards in the viewed content and is meant for controlled inclusion.

## Integration Points
This file can be included by demodulator or board code that wants generic wrappers around installed tuner ops. It is separate from the main `tda8261.c` implementation and does not share that driver's private state.

## Risks
The `frequency` argument to `tda8261_set_frequency()` is unused, so callers may assume a direct set that does not occur unless the property cache was already updated. Bandwidth is a FIXME constant. Because helper names overlap with functions in `tda8261.c`, include context must avoid symbol collisions.

## Test and Build Signals
Build validation should confirm no duplicate static symbol conflicts in includers. Runtime signals are delegated tuner ops returning success, logged errors on invalid tuner callbacks, and callers not depending on the placeholder bandwidth for precise filtering.
