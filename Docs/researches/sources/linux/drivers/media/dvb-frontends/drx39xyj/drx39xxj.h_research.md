# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/drx39xxj.h

## Purpose

`drx39xxj.h` is the public attach/state header for the Micronas DRX39xxJ frontend driver. It exposes the driver state shape used by the implementation and provides a Kconfig-gated attach function for board drivers.

## Important APIs/Data Structures

`struct drx39xxj_state` stores the host I2C adapter, a pointer to the generic `struct drx_demod_instance`, the embedded DVB frontend object, an I2C gate-open bit, and a firmware pointer.

`drx39xxj_attach(struct i2c_adapter *i2c)` is declared when `CONFIG_DVB_DRX39XYJ` is reachable. When the driver is disabled, an inline fallback returns `NULL`.

## Control Flow

This header only gates attach availability. Runtime control flow belongs to the implementation: callers pass an I2C adapter to `drx39xxj_attach()`, receive a `struct dvb_frontend *` on success, or receive `NULL` when the driver is disabled or attach fails.

## Dependencies

The header includes Linux DVB frontend headers and `drx_driver.h` for `struct drx_demod_instance`. It depends on the `CONFIG_DVB_DRX39XYJ` Kconfig symbol to choose real declaration versus stub.

## Integration Points

Board bridge drivers include this header to instantiate the DRX39xxJ frontend. The embedded `struct dvb_frontend` integrates with the DVB core, while `struct drx_demod_instance` integrates with the vendor-style DRX driver abstraction defined in `drx_driver.h`.

## Risks

The exposed state structure couples implementation and consumers if external code reaches into `demodulator_priv`. The disabled attach stub silently returns `NULL` without logging, so callers need robust fallback/error handling.

## Test/Build Signals

Build tests should cover enabled and disabled `CONFIG_DVB_DRX39XYJ` cases. Runtime attach tests should verify a non-NULL frontend, initialized `demod` pointer, firmware reference lifetime, and correct I2C-gate behavior through operations supplied by the implementation.
