# Research: sources/linux/drivers/media/dvb-frontends/stb6100_cfg.h

## Purpose
`stb6100_cfg.h` provides small static helper wrappers around STB6100 tuner operations. The helpers let a demodulator or board-specific source set either frequency or bandwidth through `tuner_ops.set_params()` while preserving the other property-cache field.

## Important APIs/Data Structures
- `stb6100_get_frequency()` calls `fe->ops.tuner_ops.get_frequency()`.
- `stb6100_set_frequency()` writes `dtv_property_cache.frequency`, temporarily zeroes `bandwidth_hz`, calls `tuner_ops.set_params()`, then restores bandwidth.
- `stb6100_get_bandwidth()` calls `fe->ops.tuner_ops.get_bandwidth()`.
- `stb6100_set_bandwidth()` writes `dtv_property_cache.bandwidth_hz`, temporarily zeroes `frequency`, calls `tuner_ops.set_params()`, then restores frequency.
- All helpers operate on `struct dvb_frontend`, `struct dvb_frontend_ops`, `struct dvb_tuner_ops`, and `struct dtv_frontend_properties`.

## Control Flow
Each getter checks whether the corresponding tuner op exists before calling it and returns any negative error. Each setter edits the frontend property cache so the STB6100 `.set_params` implementation changes only the requested dimension. The wrappers restore the saved cache field after `set_params()` returns.

## Dependencies
- Includes DVB frontend headers for operation and property-cache types.
- Depends on the STB6100 attach path, or any equivalent tuner implementation, having populated `fe->ops.tuner_ops`.
- It does not include `stb6100.h` and does not touch STB6100 registers directly.

## Integration Points
- Intended for inclusion by frontend drivers that need simple STB6100 frequency/bandwidth adapter functions.
- Integrates with `stb6100.c` through the generic DVB tuner operation table rather than direct symbols.
- Contrasts with `stb6100_proc.h`, which performs the same cache-preserving logic while also toggling the frontend I2C gate.

## Risks
- On error, `stb6100_set_frequency()` and `stb6100_set_bandwidth()` restore only the field they intentionally suppressed, leaving the newly requested field in the property cache even if hardware programming failed.
- If `tuner_ops.set_params` is absent, setters return success after changing the property cache without touching hardware.
- No locking protects property-cache mutation, so concurrent frontend operations could observe transient zeroed fields.
- The header defines non-`inline` static functions; safe for inclusion in C files, but unused-function warnings depend on compiler settings.

## Test/Build Signals
- Compile users should include this header in only C files that need the static helpers.
- Unit-style tests can use fake `dvb_frontend`/`dvb_tuner_ops` callbacks to verify property-cache restoration and negative error propagation.
- Hardware tests should verify frequency-only and bandwidth-only changes do not unintentionally retune the other parameter.
