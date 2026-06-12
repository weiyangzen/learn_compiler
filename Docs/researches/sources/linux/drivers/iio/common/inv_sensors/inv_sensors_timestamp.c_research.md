# Research: sources/linux/drivers/iio/common/inv_sensors/inv_sensors_timestamp.c

## Purpose
This file implements common timestamp estimation for InvenSense sensors. It tracks chip clock period, output data rate changes, interrupt timing, FIFO sample counts, and jitter-adjusted timestamp alignment.

## Important APIs/Data Structures
Exported APIs include `inv_sensors_timestamp_init()`, `inv_sensors_timestamp_update_odr()`, `inv_sensors_timestamp_interrupt()`, and `inv_sensors_timestamp_apply_odr()` in namespace `IIO_INV_SENSORS_TIMESTAMP`. The code operates on `struct inv_sensors_timestamp`, its accumulator, chip parameters, current multiplier, pending multiplier, period, and interrupt interval fields.

## Control Flow
Initialization seeds theoretical clock period and initial ODR. ODR updates either queue a new multiplier for FIFO-safe application or apply immediately when FIFO is off. Each interrupt updates measured interval/period estimates, initializes or aligns the next sample timestamp, and applies jitter bounds. Applying ODR recalculates timestamps relative to the current FIFO position.

## Dependencies
It depends on math64 division helpers, kernel types, and the public InvenSense timestamp header.

## Integration Points
FIFO-capable InvenSense IIO drivers call this helper from interrupt handlers and sample-drain code to assign stable timestamps to samples.

## Risks
Period validation rejects measurements outside jitter bounds, so bad sample counts or interrupt timestamps can prevent convergence. ODR changes during FIFO operation are intentionally deferred and can return `-EAGAIN`. Arithmetic uses nanosecond-scale signed 64-bit values and must avoid overflow for long intervals.

## Test/Build Signals
Build should export GPL namespace symbols. Runtime validation includes stable timestamps at initial ODR, convergence after interrupts, correct behavior across FIFO sample batches, `-EAGAIN` on overlapping ODR changes, and sane timestamps after ODR apply.
