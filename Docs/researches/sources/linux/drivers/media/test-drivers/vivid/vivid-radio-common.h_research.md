# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-radio-common.h

## Purpose
`vivid-radio-common.h` defines shared vivid radio frequency ranges, band indexes, and common radio frequency/RDS helper prototypes.

## Important APIs/Data Structures
The header defines FM, AM, and SW frequency range constants in V4L2 low-frequency units, `enum { BAND_FM, BAND_AM, BAND_SW, TOT_BANDS }`, `extern const struct v4l2_frequency_band vivid_radio_bands[TOT_BANDS]`, and prototypes for get/set frequency and RDS initialization.

## Control Flow
Radio RX/TX code uses the range constants and `vivid_radio_bands` to enumerate and clamp frequencies. Frequency changes call the common setter to recalculate signal/RDS state.

## Dependencies
It requires V4L2 frequency-band types and `struct vivid_dev` visibility from includers.

## Integration Points
Included by radio common, RX, TX, controls, and kthread files that need radio constants or helper declarations.

## Risks
The constants are ABI-visible through enum frequency band results; incorrect units would break userspace tuning. Band enum order must match the array order in the `.c` file.

## Test/Build Signals
Build catches type visibility and symbol mismatches. Runtime validation is frequency-band enumeration for all three bands and clamped tuning behavior.
