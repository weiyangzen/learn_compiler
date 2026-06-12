# Research: sources/linux/drivers/iio/adc/envelope-detector.c

## Purpose

This file implements a virtual IIO ADC-like envelope detector built from a DAC output and a comparator interrupt. It binary-searches the DAC threshold to estimate the peak level of an alternating input signal and exposes the result as one `IIO_ALTVOLTAGE` channel with raw and scale attributes.

## Important APIs/Data Structures

`struct envelope` stores comparator latch state protected by a spinlock, read-side state protected by a mutex, comparator IRQ metadata, the DAC IIO channel, delayed work for compare timeout, tunables (`comp_interval`, `invert`), DAC maximum raw value, binary-search bounds, and a completion.

The IIO channel has ext_info attributes `invert` and `compare_interval`. The read path is `envelope_detector_read_raw`; DAC operations use the IIO consumer APIs `iio_write_channel_raw`, `iio_read_channel_scale`, `iio_get_channel_type`, and `iio_read_max_channel_raw`.

## Control Flow

Probe allocates the IIO device, initializes locks, completion, and delayed work, gets the DAC channel named `dac`, requests the comparator IRQ named `comp`, derives the inverse IRQ trigger type, verifies that the DAC channel is `IIO_VOLTAGE`, reads the DAC maximum raw value, and registers the IIO device.

A raw read takes `read_lock`, initializes binary-search bounds according to `invert`, calls `envelope_detector_setup_compare`, and waits for completion. Each compare step chooses a midpoint, writes a safe DAC level, clears the comparator latch, writes the actual DAC threshold, then schedules delayed work after `comp_interval` milliseconds. The timeout worker checks whether the comparator IRQ latched during the interval and moves the binary-search low or high bound accordingly, then starts the next step. When high and low are adjacent, the completion fires and the read returns the final DAC-level estimate, inverted if requested.

The comparator ISR sets the latch and disables the IRQ with `disable_irq_nosync` to avoid interrupt floods. `envelope_detector_comp_latch` reads and clears the latch, re-enables/synchronizes the IRQ when needed, and handles pending IRQ races.

## Dependencies

The driver depends on platform/OF probing, IIO core, IIO consumer DAC access, IRQ APIs including trigger type changes, delayed work, completions, mutexes, and spinlocks. It binds to `axentia,tse850-envelope-detector`.

## Integration Points

The hardware integration is a comparator output wired to an IRQ and a DAC channel supplied through IIO consumer lookup named `dac`. Userspace sees a single IIO alternative-voltage channel. The scale is delegated to the DAC channel scale so the virtual reading tracks the DAC's physical units.

The `invert` sysfs attribute flips comparator polarity by changing IRQ trigger type to the precomputed inverse trigger and adjusts returned raw values. `compare_interval` controls settling/observation time per binary-search step.

## Risks

The read path can wait indefinitely on `wait_for_completion` if an unexpected logic path neither schedules timeout work nor completes; current DAC write errors complete with a negative level. IRQ trigger inversion depends on the original trigger type being one of the edge or level flags; unusual trigger configurations may produce a zero inverse trigger.

The comparator latch code carefully handles pending interrupts after re-enable; simplifying it could reintroduce false positives or interrupt floods. `compare_interval` is capped at 1000 ms but can still make raw reads slow because each read performs a binary search over the DAC range.

## Test/Build Signals

Build coverage requires IIO core, IIO consumer support, IRQ handling, and OF platform probing. Runtime checks should verify probe failure when no DAC exists or the DAC is not voltage type, raw reads converge over the expected DAC range, scale matches the DAC scale, `invert` changes IRQ polarity and result orientation, and `compare_interval` accepts only values up to 1000.
