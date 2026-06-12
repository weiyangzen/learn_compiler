# Research: sources/linux/drivers/gpu/drm/i915/display/dvo_ch7xxx.c

## Purpose
- Implements i915 DVO operations for Chrontel CH7xxx DVI encoder chips, including CH7010/7011/7009/7301 variants.
- Handles I2C detection, DVI connection detection, mode validation, PLL/timing programming, DPMS, state query, register dumping, and cleanup.

## Important APIs/Data Structures
- Register macros cover vendor/device IDs, clock mode, GPIO/hotplug, input format, connection detect, DAC/clock outputs, PLL/timing control, power management, and sync polarity.
- `ch7xxx_ids[]` and `ch7xxx_dids[]` map raw vendor/device bytes to names.
- `struct ch7xxx_priv` stores a `quiet` flag to suppress expected probe failures.
- `ch7xxx_ops` exports the `intel_dvo_dev_ops` callback table.

## Control Flow
- Init allocates private state, suppresses noisy read failures, reads vendor and device IDs over I2C, validates them against known tables, then enables normal logging.
- Detect temporarily powers DVI logic, reads the connection-detect register, restores original power state, and returns connected/disconnected based on the DVI detect bit.
- Mode validation rejects clocks above 165 MHz.
- Mode set chooses PLL coefficients based on a 65 MHz threshold, writes timing control registers, programs sync polarity from DRM mode flags, and routes VGA sync outputs.
- DPMS writes either DVI power-up bits or flat-panel power-down; state query reads those bits back.

## Dependencies
- Depends on i915 DVO core structures, DRM mode flags/logging, I2C transfer APIs, and the i915 Makefile output object list.

## Integration Points
- Used by i915's legacy DVO output probing path for Chrontel DVI transmitters.
- The detect/mode/DPMS callbacks are invoked through the generic `intel_dvo_device` abstraction.

## Risks
- I2C read/write failures in detection and programming can degrade silently in some paths.
- Mode programming only handles two clock ranges with fixed magic values, which may not cover all board/chip variants.
- Connection detection temporarily changes power state; restore failures could leave the transmitter in the wrong power mode.
- The code is legacy and hardware-specific, so broad automated runtime coverage is unlikely.

## Test/Build Signals
- Build verifies compatibility with current DVO core callback signatures.
- Runtime signals include successful VID/DID probe logs, DVI connection detection, mode set under/over 65 MHz, DPMS behavior, and register dumps.
