# Research: sources/linux/drivers/media/i2c/tvaudio.c

## Purpose

`tvaudio.c` is a generic V4L2 I2C subdevice driver for many legacy TV sound decoder and audio mux chips. Instead of one chip-specific driver, it uses a descriptor table that maps I2C address ranges and optional detection callbacks to register initialization sequences, volume/bass/treble converters, input routing fields, and audio-standard detection/mode callbacks.

## Important APIs and Data Structures

- `struct CHIPDESC` describes each supported chip: name, address range, module enable option, optional probe/check/init callbacks, feature flags, initialization command, control registers, conversion functions, tuner-mode callbacks, and input routing maps.
- `struct CHIPSTATE` stores the V4L2 subdev, control handler, volume/balance cluster, selected `CHIPDESC`, shadow register bytes, mute/input/radio/mode state, timer, and optional kthread.
- `audiocmd` represents command sequences sent over I2C.
- Generic helpers `chip_write()`, `chip_write_masked()`, `chip_read()`, `chip_read2()`, and `chip_cmd()` implement I2C access and shadow tracking.
- Per-chip callbacks cover TDA9840, TDA985x, TDA9873, TDA9874A/H, TDA9875, TEA6300/6320/6420, TDA8425, PIC16C54, and TA8874Z behavior.
- V4L2 ops include audio routing, tuner get/set, radio/std/frequency handling, control handling, and status logging.

## Control Flow

Probe allocates state, initializes the V4L2 I2C subdev, scans `chiplist` for an enabled descriptor whose address range matches and whose `checkit()` callback accepts the device, then initializes the chip through either a descriptor-specific initializer or an `audiocmd`. Controls are created conditionally from descriptor feature flags. If the descriptor needs delayed audio-mode checking, probe starts a freezable kthread and timer.

The kthread wakes after frequency changes or explicit tuner requests, skips radio mode, reads detected subchannels through `getrxsubchans()`, selects the best available mode relative to requested `audmode`, calls `setaudmode()`, and schedules another check two seconds later. Control writes update mute routing, clustered volume/balance, bass, and treble. Routing changes update the input selector unless muted. Remove deletes the timer, stops the kthread, unregisters the subdev, and frees controls.

## Dependencies

The driver depends on Linux I2C master send/receive and transfer operations, timers, kthreads, freezer support, V4L2 subdev/control/tuner APIs, `media/i2c/tvaudio.h` address definitions, and module parameters for per-chip enablement and TDA9874A setup.

## Integration Points

The I2C id table intentionally exposes only the fake `"tvaudio"` id; actual chip type is auto-detected from address and optional register probes. Parent TV card drivers use V4L2 subdev tuner, audio, and video operations to change standards, frequencies, audio modes, and input routing. Module parameters can enable or disable individual chip families and tune TDA9874A SIF/AM/standard behavior.

## Risks

- The driver covers many unrelated chips with one mutable descriptor model, increasing risk of regressions from shared helper changes.
- Shadow register tracking has an in-source FIXME in `chip_cmd()`, so masked writes may rely on imperfect cached state.
- Several chip descriptions share address ranges, making module-parameter defaults and `checkit()` quality important.
- Some callbacks and conversion functions return raw `-1` or boolean-like values instead of standard errno.
- The asynchronous kthread changes hardware mode after a delay, so tuner mode can change after the initiating ioctl returns.
- Legacy platform assumptions and address conflicts are explicitly noted for TEA and TA8874Z chips.

## Test and Build Signals

Build should validate all V4L2 tuner/control symbols and `media/i2c/tvaudio.h` address constants. Runtime signals include correct chip auto-detection logs, control creation matching descriptor flags, successful mute/routing/volume writes, no I/O warnings from generic I2C helpers, frequency changes scheduling delayed audio mode detection, and clean remove with timer deletion and kthread stop.
