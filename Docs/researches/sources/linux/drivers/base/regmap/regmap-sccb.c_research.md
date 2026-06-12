# Research: sources/linux/drivers/base/regmap/regmap-sccb.c

## Purpose

This file adapts regmap to SCCB, the camera-oriented serial control protocol commonly carried over an I2C controller. It models SCCB-specific read sequencing while reusing SMBus helpers underneath.

## Important APIs and Data Structures

- Capability helper: `sccb_is_available()`
- Transport callbacks:
  - `regmap_sccb_read()`
  - `regmap_sccb_write()`
- Bus selector: `regmap_get_sccb_bus()`
- Public initializers:
  - `__regmap_init_sccb()`
  - `__devm_regmap_init_sccb()`
- Bus descriptor: `regmap_sccb_bus`

## Control Flow

`regmap_get_sccb_bus()` accepts only 8-bit registers and 8-bit values, and only when the adapter advertises enough SMBus functionality for the emulation path. Otherwise it returns `-ENOTSUPP`.

The read path locks the adapter segment, sends an SCCB-style write phase that places the target register on the bus, then performs a separate byte read phase using `__i2c_smbus_xfer()`. This mirrors SCCB’s two-cycle addressing and read behavior rather than a normal repeated-start I2C register read.

The write path is simpler and maps directly to `i2c_smbus_write_byte_data()`, representing SCCB’s three-phase write cycle.

Initialization is the usual regmap wrapper around the selected bus and `&i2c->dev`.

## Dependencies

- Linux I2C/SMBus helpers, including internal `__i2c_smbus_xfer()` and bus-segment locking.
- Regmap core for formatting and lifecycle management.

## Integration Points

- Intended for SCCB devices such as some image sensors that are controlled through I2C adapters but do not use standard I2C register-read semantics.
- Reuses standard regmap config formatting for register and value widths but hard-restricts them to 8 bits each.

## Risks

- The adapter capability check is minimal and assumes SMBus operations are a valid SCCB emulation strategy.
- SCCB and I2C are similar but not identical; devices or controllers with timing/protocol quirks may still require custom handling outside this generic bridge.
- Only byte-wide registers and values are supported.

## Test and Build Signals

- No dedicated tests are present.
- Most confidence comes from the simplicity of the wrapper and from integration with SCCB-compatible adapters and devices.
