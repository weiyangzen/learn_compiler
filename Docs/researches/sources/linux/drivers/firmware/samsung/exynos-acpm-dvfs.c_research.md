# Research: sources/linux/drivers/firmware/samsung/exynos-acpm-dvfs.c

## Purpose
This file implements ACPM DVFS helper operations for setting and getting firmware-managed clock rates through the Exynos ACPM protocol.

## Important APIs/Data Structures
The exported service functions are `acpm_dvfs_set_rate()` and `acpm_dvfs_get_rate()`. They use `struct acpm_xfer` from `exynos-acpm.h` and four-word ACPM command buffers. Bit fields encode clock ID and request type, with request types `ACPM_DVFS_FREQ_REQ` and `ACPM_DVFS_FREQ_GET`.

## Control Flow
`acpm_dvfs_set_rate()` builds a four-word command containing the clock ID, requested frequency in kHz, request type, and a millisecond timestamp. It sets up a transfer without a response buffer and calls `acpm_do_xfer()`. `acpm_dvfs_get_rate()` builds a get-rate command, configures the same buffer as both TX and RX, calls `acpm_do_xfer()`, and returns response word 1 converted from kHz to Hz, or 0 on error.

## Dependencies
The file depends on bitfield helpers, ACPM protocol handle definitions, ktime, unit constants, and the core `acpm_do_xfer()` implementation.

## Integration Points
`exynos-acpm.c` installs these functions into `handle.ops.dvfs_ops` during `acpm_setup_ops()`. Clock drivers using an ACPM handle call through those ops to interact with firmware-managed DVFS clocks.

## Risks
`acpm_dvfs_get_rate()` collapses all transfer errors into a 0 Hz return, which can be ambiguous if callers do not separately validate rate availability. Frequency conversion assumes firmware units are kHz and that `unsigned long` can hold the returned Hz value. The set-rate path does not request a response, so firmware-side semantic failures may only be visible through transfer-level errors.

## Test/Build Signals
Build requires the ACPM composite object. Runtime signals include successful ACPM transfers on the configured channel, clock rate changes reflected by firmware, and nonzero get-rate values for valid clock IDs. Errors should be visible through `acpm_do_xfer()` logs or 0 get-rate returns.
