# Research: sources/linux/drivers/input/misc/arizona-haptics.c

## Purpose
This file implements a force-feedback haptics input driver for Wolfson/Cirrus Arizona MFD devices. It exposes a memless `FF_RUMBLE` input device and controls the haptics output through Arizona regmap registers and ASoC DAPM pin routing.

## Important APIs and Data Structures
`struct arizona_haptics` holds the parent `struct arizona`, input device, work item, mutex field, and current intensity. The main functions are `arizona_haptics_play()`, `arizona_haptics_work()`, `arizona_haptics_close()`, and `arizona_haptics_probe()`.

The input force-feedback API is `input_ff_create_memless()`, with `arizona_haptics_play()` translating rumble magnitude/direction into the hardware intensity byte.

## Control Flow
Probe obtains the parent Arizona device, configures actuator type in `ARIZONA_HAPTICS_CONTROL_1`, initializes work, allocates an input device, enables `FF_RUMBLE`, creates a memless FF handler, and registers the device.

On playback, the memless callback computes `haptics->intensity` from `strong_magnitude` and schedules work. The worker requires a valid DAPM context. Nonzero intensity writes phase 2 intensity, enables the haptics control bit, enables the `HAPTICS` DAPM pin, and syncs DAPM. Zero intensity disables the DAPM pin, syncs, and clears the haptics control bit. Close cancels pending work and disables the pin.

## Dependencies
The driver depends on the Arizona MFD core, Arizona platform data/register definitions, regmap, ASoC DAPM, and Linux input force-feedback support.

## Integration Points
It is a platform driver named `arizona-haptics` and expects its parent device data to be `struct arizona`. Audio routing must provide a DAPM pin named `HAPTICS`; without it the driver logs errors and playback returns busy.

## Risks
`struct arizona_haptics` declares a mutex but this file does not initialize or use it; intensity updates rely on the memless callback/work sequencing. Missing DAPM context prevents operation after probe. Actuator scaling differs depending on `pdata.hap_act`, so incorrect platform data changes output polarity/magnitude.

## Test and Build Signals
Build requires MFD Arizona and ASoC headers. Runtime tests should verify input device registration, memless rumble playback, DAPM pin enable/disable, intensity register writes, close-time work cancellation, and graceful failure when no DAPM context exists.
