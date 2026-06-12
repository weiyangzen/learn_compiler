# Research: sources/linux/include/linux/platform_data/bh1770glc.h

## Purpose
Defines platform data for ROHM BH1770GLC and OSRAM SFH7770 combined proximity and ambient-light sensors.

## Important APIs/Data Structures
LED current macros are defined inside `struct bh1770_platform_data`. The struct stores `led_def_curr`, `glass_attenuation`, and interrupt resource setup/release callbacks. `BH1770_NEUTRAL_GA` defines a neutral attenuation scale.

## Control Flow
The sensor driver reads default LED current and attenuation during probe and calls resource callbacks to manage interrupt wiring.

## Dependencies
No includes are present; uses `__u8` and `__u32` from the including context.

## Integration Points
Connects board optical calibration and interrupt resource management to the BH1770GLC/SFH7770 sensor driver.

## Risks
Incorrect attenuation directly skews light calculations. Callback errors can disable interrupt-driven sensing. The macro definitions inside the struct are unusual but preprocessor-visible globally.

## Test/Build Signals
Build sensor users and validate lux/proximity readings against known lighting, plus interrupt setup/release behavior.
