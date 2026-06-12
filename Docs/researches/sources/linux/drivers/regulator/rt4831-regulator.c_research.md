# Research: sources/linux/drivers/regulator/rt4831-regulator.c

## Purpose
This platform driver registers the Richtek RT4831 display supply regulators provided by a parent MFD/regmap device. It exposes one LCM bias regulator with bypass support and two positive/negative DSV rails with enable and active-discharge support.

## Important APIs/Data Structures
- `rt4831_regulator_descs[]` defines `DSVLCM`, `DSVP`, and `DSVN`.
- `rt4831_dsvlcm_ops` supports voltage selection, bypass, and error flags.
- `rt4831_dsvpn_ops` supports voltage selection, enable/disable, active discharge, and error flags.
- `rt4831_get_error_flags()` maps OTP and rail-specific over-current/short flags from `RT4831_REG_FLAGS`.

## Control Flow
Probe obtains the parent regmap, sets `RT4831_REG_DSVEN` to normal DSV mode, prepares a regulator config with parent device and regmap, then registers the three descriptors. Bypass operations on `DSVLCM` update the DSV mode field. DSVP and DSVN use individual enable and active-discharge bits in the same control register.

## Dependencies
The driver depends on a parent platform device with a regmap, platform-device IDs, regmap regulator helpers, and the regulator core. It binds as `rt4831-regulator`.

## Integration Points
This file is meant to be instantiated by the RT4831 parent driver. Device tree regulator child names are `DSVLCM`, `DSVP`, and `DSVN` under `regulators`.

## Risks
Probe forces normal DSV mode before registration, which may override bootloader configuration. Error reporting is read-only and does not clear flags. The driver imports `regulator/consumer.h` but does not use consumer APIs, suggesting no inter-rail dependency is enforced here.

## Test/Build Signals
Build with platform, regmap, and regulator support. Runtime validation should confirm all three rails register, normal mode is programmed at probe, bypass toggles only the LCM mode field, active discharge bits map to the expected rails, and error flags are rail-specific.
