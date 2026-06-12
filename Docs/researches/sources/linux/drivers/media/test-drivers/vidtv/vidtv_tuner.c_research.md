# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_tuner.c

## Purpose
This file implements the vidtv virtual DVB tuner as an I2C driver. It simulates tuner hardware state, validates requested frequencies/bandwidths against configured valid channels, models tuning delays, and reports lock status and signal strength through DVB tuner operations.

## Important APIs/Data Structures
- `struct vidtv_tuner_cnr_to_qual_s` maps delivery-system modulation/FEC combinations to acceptable and good CNR values.
- Static CNR tables cover DVB-C, DVB-S, DVB-S2, and DVB-T/T2-like configurations.
- `struct vidtv_tuner_hardware_state` stores simulated sleep state, lock status, IF frequency, tuned frequency, and bandwidth.
- `struct vidtv_tuner_dev` binds the frontend, hardware state, and copied `vidtv_tuner_config`.
- `vidtv_tuner_ops` implements init, sleep, suspend, resume, set_params, set_config, get frequency/bandwidth/IF/status, and RF strength.

## Control Flow
Probe allocates `vidtv_tuner_dev`, attaches tuner ops to the DVB frontend, stores config, and sets `fe->tuner_priv` to the I2C client. Tuning calls validate requested frequency and bandwidth against tuner info, check that the frequency matches or is within configured shift tolerance for the selected delivery system, set lock state, and sleep for mock tune delay. Signal strength reuses the shift calculation and CNR tables to return strong, degraded, or interpolated values.

## Dependencies
The driver depends on Linux I2C/module/allocation APIs and DVB frontend definitions. It includes only `vidtv_tuner.h` locally for configuration. Frequency lists and delay settings are supplied as platform data by the vidtv bridge/demod setup.

## Integration Points
The vidtv bridge creates the I2C device and passes platform data. The DVB frontend calls these tuner ops during tuning, status polling, and signal-quality queries. The demodulator and userspace tuning tools observe the simulated lock and strength behavior through standard DVB APIs.

## Risks
The implementation assumes valid platform data and a non-null frontend during probe. Unsupported delivery systems return errors, so expanding standards requires updating both frequency selection and CNR mapping. The shift calculation uses absolute differences on unsigned-like frequency values and must stay within safe ranges. `set_config` blindly copies caller data into the device configuration.

## Test/Build Signals
Build signals include successful module compilation and I2C driver registration. Runtime signals include successful frontend attach, lock on configured valid frequencies, no lock outside frequency/shift limits, expected mock delays, and plausible RF strength for supported modulation/FEC combinations.
