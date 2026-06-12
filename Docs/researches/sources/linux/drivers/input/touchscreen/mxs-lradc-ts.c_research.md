# Research: sources/linux/drivers/input/touchscreen/mxs-lradc-ts.c

## Purpose

This file implements the Freescale MXS LRADC touchscreen child driver. It uses the LRADC hardware's touch-detect, virtual channels, delay units, and plate switching to measure resistive touchscreen X, Y, and pressure.

## Important APIs/Data Structures

- `struct mxs_lradc_ts` stores the parent LRADC device, MMIO base, input device, current state-machine plate, sample validity, measured coordinates/pressure, oversampling parameters, settling delay, and spinlock.
- `enum mxs_lradc_ts_plate` defines the state machine: touch detect, X sample, Y sample, pressure sample, and validity sample.
- `struct state_info` maps SoC-specific MX23/MX28 plate-control bits.
- `mxs_lradc_setup_ts_channel()` and `mxs_lradc_setup_ts_pressure()` program accumulation and delay-triggered conversions.
- `mxs_lradc_handle_touch()` advances the measurement state machine from IRQ context.

## Control Flow

Probe gets the parent LRADC state, maps registers, reads touchscreen wire and sampling properties from the parent device node, resets the block, initializes SoC-specific touchscreen type, requests the touch/channel IRQs, and registers a single-touch input device. Input open enables touch-detect circuitry. Input close disables touch IRQs/conversions and powers down plate drive.

When a touch-detect IRQ fires, the driver disables touch-detect IRQs and begins with Y measurement because its plate configuration is close to detection mode. Channel IRQs then advance through Y, X, pressure, and a dummy validity conversion. A sample is reported only if touch is still detected after measurements; if touch remains down, the loop repeats, otherwise a release event is emitted and touch-detect IRQs are re-enabled.

## Dependencies

The driver depends on the MXS LRADC MFD parent, MMIO register definitions, platform resources, OF properties, IRQ mapping, input core, spinlocks, and STMP reset helpers.

## Integration Points

It binds as platform driver `mxs-lradc-ts` below the LRADC MFD. The parent device node supplies `fsl,lradc-touchscreen-wires`, optional `fsl,ave-ctrl`, `fsl,ave-delay`, and `fsl,settling`, and IRQ resources named `mxs-lradc-touchscreen`, `mxs-lradc-channel6`, and `mxs-lradc-channel7`. It consumes virtual channels 6 and 7 while enabled.

## Risks

The driver shares LRADC hardware with buffered capture users and reserves two virtual channels while active. State transitions happen in IRQ context under a spinlock, so register ordering and IRQ clearing are sensitive. Pressure calculation divides by the second measurement and substitutes a midpoint value on zero. Bad oversampling/delay properties fail probe; marginal settling values can produce false touches or noisy coordinates.

## Test/Build Signals

Build requires MXS LRADC MFD headers, OF, platform IRQ, and input support. Runtime tests should validate all three IRQ lines, open/close channel reservation behavior, touch/release state-machine transitions, pressure reporting, sample filtering when touch is released mid-measurement, and property validation boundaries.
