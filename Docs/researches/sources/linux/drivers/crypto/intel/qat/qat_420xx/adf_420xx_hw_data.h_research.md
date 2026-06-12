# Research: sources/linux/drivers/crypto/intel/qat/qat_420xx/adf_420xx_hw_data.h

## Purpose
This header publishes the constants and entry points needed to describe QAT 420xx hardware to the generic ADF driver layer.

## Important APIs/Data Structures
- Defines family-wide constants for accelerator-engine counts and masks, admin AE mask, parity/error masks, SSM feature-enable bits, firmware filenames, rate-limiting parameters, and AE clock frequency.
- Declares `adf_init_hw_data_420xx()` and `adf_clean_hw_data_420xx()`, the functions used by the generic family driver to populate and release `struct adf_hw_device_data`.

## Control Flow
- The constants here are consumed by `adf_420xx_hw_data.c` to fill capability masks, error-handling structures, firmware naming, and RL/clock data.
- The function declarations provide the family-specific hook points expected by the rest of the `qat_420xx` driver.

## Dependencies
- Includes `<adf_accel_devices.h>` for `struct adf_hw_device_data`.
- Assumes the wider QAT common layer defines the enum values, helper callbacks, and service IDs referenced by the C file.

## Integration Points
- This header is the narrow public face of the `420xx` hardware-description layer inside the QAT driver family.
- Firmware filename macros must stay aligned with packaging and loader conventions outside this source subset.

## Risks
- Incorrect masks or throughput constants here would quietly skew error handling, feature exposure, or rate limiting across the entire family.
- Because the header centralizes hardware constants, stale values after a hardware revision would propagate broadly.

## Test/Build Signals
- Build signal is successful compilation of `adf_420xx_hw_data.c` and any generic driver code that includes this header.
- Runtime signal is indirect: the initialized `struct adf_hw_device_data` should reflect these constants in observed capabilities, firmware names, and rate-limiting behavior.
