# Research: sources/linux/drivers/regulator/qcom_usb_vbus-regulator.c

## Purpose

This file implements a small Qualcomm PMIC USB VBUS output regulator driver. It exposes the PM8150B VBUS OTG output as a regulator with enable/disable and current-limit control through regmap-backed PMIC registers.

## Important APIs/data structures

- `curr_table` lists supported current limits from 500 mA through 3 A.
- `qcom_usb_vbus_reg_ops` uses generic regmap regulator helpers for enable, disable, is-enabled, get-current-limit, and set-current-limit.
- `qcom_usb_vbus_rdesc` is the global regulator descriptor named `usb_vbus`. Probe fills its enable and current-selector register offsets from the DT base address.
- Register constants include `CMD_OTG`, `OTG_EN`, `OTG_CURRENT_LIMIT_CFG`, `OTG_CURRENT_LIMIT_MASK`, `OTG_CFG`, and `OTG_EN_SRC_CFG`.

## Control flow

`qcom_usb_vbus_regulator_probe()` reads the child node `reg` property as the PMIC base address, obtains the parent regmap, reads regulator init data from DT, patches the descriptor with enable and current-limit register addresses, and registers the regulator. After successful registration it clears `OTG_EN_SRC_CFG` in `OTG_CFG`, disabling hardware VBUS enable logic so software/regulator control owns the output enable.

## Dependencies

The driver depends on platform and OF APIs, the regulator core and OF regulator helpers, and a parent regmap. It uses generic regulator regmap helper callbacks rather than custom register access.

## Integration points

The OF match table binds `qcom,pm8150b-vbus-reg`. The node must provide `reg` for the PMIC base offset and regulator constraints usable by `of_get_regulator_init_data()`. Consumers use regulator APIs to turn USB VBUS on/off and set current limits.

## Risks

`qcom_usb_vbus_rdesc` is a static descriptor modified during probe, so multiple instances with different base addresses would share mutable register fields. The driver assumes clearing hardware enable-source control after registration is sufficient and does not check the `regmap_update_bits()` return value. Current-limit choices are limited to the hard-coded table and selector mask.

## Test/build signals

Build requires regulator and regmap support. Probe failures are explicit for missing `reg`, missing parent regmap, missing regulator init data, and registration failure. Runtime testing should verify enable bit writes, current-limit selector behavior for all table entries, and that `OTG_EN_SRC_CFG` is cleared after probe.
