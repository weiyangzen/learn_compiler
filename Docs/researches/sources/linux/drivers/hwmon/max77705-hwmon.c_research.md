# Research: sources/linux/drivers/hwmon/max77705-hwmon.c

## Purpose
`max77705-hwmon.c` is a platform hwmon child driver for the MAX77705 MFD. It exposes charger/system voltage and current measurements from the parent regmap.

## Important APIs/Data Structures
- `struct channel_desc` describes register address, optional average register, label, and nano-unit resolution.
- `current_channel_desc` defines input current and system current channels; only system current has an average register.
- `voltage_channel_desc` defines bypass and system voltage channels.
- `max77705_read_and_convert()` converts raw register values to hwmon millivolts or milliamps using resolution and optional signed extension.
- `max77705_hwmon_ops` supplies visibility, read, and label callbacks.

## Control Flow
Probe obtains the parent device regmap with `dev_get_regmap()` and registers a hwmon device named `max77705`. Reads select the channel descriptor, read the relevant register, sign-extend current values, and scale nano-units to hwmon units. Labels are returned from descriptor tables. Visibility exposes input and label for both voltage channels, input and label for current channels, and average only for the current channel with `avg_reg`.

## Dependencies
The driver depends on the MAX77705 MFD private register definitions, platform bus, regmap, and hwmon. It is registered as a platform driver named `max77705-hwmon`.

## Integration Points
This driver is not an I2C client itself; it relies on an MFD parent to create the platform device and own the regmap. It contributes only monitoring attributes, with no write path and no interrupt handling.

## Risks
Visibility for current labels checks `hwmon_in_label` under `hwmon_curr`, which is unusual because current labels normally use `hwmon_curr_label`; this may affect label exposure depending on hwmon core expectations. Current registers are interpreted as signed 16-bit values while voltage registers are unsigned. Resolution constants are embedded in the driver and must match parent register definitions.

## Test/Build Signals
Build requires MAX77705 MFD headers, platform driver support, regmap, and hwmon. Runtime validation should confirm the parent regmap is present, labels appear for voltage/current channels, `curr2_average` is exposed, and scaling/sign handling matches known register values.
