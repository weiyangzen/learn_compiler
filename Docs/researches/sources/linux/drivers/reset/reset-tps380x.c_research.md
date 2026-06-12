# Research: sources/linux/drivers/reset/reset-tps380x.c

## Purpose
Exposes a TI TPS380x voltage supervisor reset GPIO as a one-line reset controller.

## Important APIs/Data Structures
`struct tps380x_reset` stores `reset_controller_dev`, the reset GPIO descriptor, and reset delay in milliseconds. `struct tps380x_reset_devdata` provides min/typ/max timing values for matched chips.

## Control Flow
Probe reads match data, obtains the `reset` GPIO as `GPIOD_OUT_HIGH`, stores the maximum reset delay, configures a zero-cell one-reset controller, and registers it. Assert drives the GPIO high. Deassert drives it low and sleeps for the maximum reset time.

## Dependencies
Depends on GPIO descriptors, OF/property matching, delays, platform devices, and reset-controller core.

## Integration Points
The compatible string `ti,tps3801` selects TPS3801 timing data. Consumers reference the provider with no reset cells.

## Risks
Only assert/deassert are implemented, not pulse reset or status. Probe starts with the reset GPIO high, so consumers should expect the external device to begin held in reset until deasserted. Timing always uses the max value, which is conservative but slower.

## Test/Build Signals
Build requires gpiod and reset APIs. Runtime signals are successful GPIO acquisition, reset-controller registration, and visible GPIO transitions with the expected deassert delay.
