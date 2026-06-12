# Research: sources/linux/drivers/hwmon/surface_temp.c

## Purpose

This file implements a Surface System Aggregator Module hwmon driver for the Surface thermal sensor subsystem. It exposes up to 16 temperature channels with labels.

## Important APIs and Data Structures

SSAM request definitions fetch the available sensor bitmask, per-sensor temperature, and per-sensor name. `struct ssam_tmp_get_name_rsp` models the packed name response. `struct ssam_temp` stores the SSAM device, available sensor bitmask, and fixed-size label buffers. Temperature conversion maps SSAM values in tenths of Kelvin to millidegrees Celsius using `(raw - 2731) * 100`.

## Control Flow

Probe reads the available-sensor bitfield, allocates state, stores the bitmask, fetches labels for each present sensor using instance IDs `channel + 1`, and registers hwmon named `surface_thermal`. Visibility hides absent channels. Read callbacks fetch live temperature for the channel; string callbacks return cached labels.

## Dependencies

The driver depends on the Surface Aggregator controller and device frameworks, hwmon info API, bit operations, packed structures, endian conversion, and string copying helpers.

## Integration Points

The SSAM match table uses `SSAM_SDEV(TMP, SAM, 0x00, 0x02)`. The hwmon chip advertises `HWMON_C_REGISTER_TZ`, allowing thermal-zone consumers. Each of the 16 declared temp channels can expose input and label if present.

## Risks

Probe fails completely if any available sensor name request fails, even though other channels could be usable. Labels are accepted only if null-terminated within the response buffer. There is no cache for temperature reads, so polling maps directly to SSAM commands. The sensor bitmask is stored as signed `s16`, but bit tests remain bounded to 16 channels.

## Test and Build Signals

Build requires Surface Aggregator support and hwmon. Tests should cover no sensors, sparse bitmasks, label fetch failure, non-null-terminated labels, temperature conversion around freezing and room temperature, hidden absent channels, and SSAM read error propagation.
