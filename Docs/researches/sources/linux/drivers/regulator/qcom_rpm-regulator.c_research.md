# Research: sources/linux/drivers/regulator/qcom_rpm-regulator.c

## Purpose

This file implements the legacy Qualcomm RPM regulator driver for older RPM/MFD platforms. It exposes PM8018, PM8058, PM8901, PM8921, and SMB208 regulators to the Linux regulator framework and sends packed request words to the RPM active state.

## Important APIs/data structures

- `struct request_member` describes a bitfield inside one RPM request word: word index, mask, and shift.
- `struct rpm_reg_parts` groups all bitfields supported by one hardware request format, including voltage in mV or uV, average and peak current, pull-down, force mode, power mode, pin control, enable state, compensation mode, and frequency.
- `struct qcom_rpm_reg` is the per-regulator runtime/template object. It contains the RPM handle, lock, descriptor, request parts, RPM resource id, packed request value array, cached voltage, cached enable state, and supported force-mode booleans.
- `rpm_reg_write()` mutates a request bitfield and sends the whole request through `qcom_rpm_write()`.
- Regulator operation groups `uV_ops`, `mV_ops`, and `switch_ops` implement voltage regulators with uV or mV encodings and simple switch regulators.
- Static template objects such as `pm8018_pldo`, `pm8058_smps`, `pm8921_ncp`, and `smb208_smps` define descriptor ranges, request layouts, and capabilities. `struct rpm_regulator_data` maps each logical regulator name to an RPM resource id, template, and supply.

## Control flow

`rpm_reg_probe()` retrieves the parent `struct qcom_rpm`, obtains the matched regulator array from OF match data, then iterates all regulators in the array. Each entry is copied from its template with `devm_kmemdup()`, assigned a resource id, RPM handle, descriptor name, supply, OF match string, and parse callback, then registered with `devm_regulator_register()`.

DT parsing occurs through `rpm_reg_of_parse()`. It handles `bias-pull-down`, required `qcom,switch-mode-frequency` for regulators with a frequency field, `qcom,power-mode-hysteretic`, and `qcom,force-mode`. The helper maps frequencies through a fixed table and force mode through the width and supported capability flags before caching those bitfield values in the pending request image.

At runtime, set-voltage callbacks compute a voltage from the regulator linear ranges and cache it. If enabled, the new voltage is written immediately to the RPM; otherwise it is written on enable. Enable and disable callbacks write either the voltage field or the enable-state field, depending on regulator type. Load changes write average current in mA, clamped to the request bitfield maximum.

## Dependencies

The driver depends on the Linux platform, OF, MFD Qualcomm RPM, and regulator frameworks. It uses RPM resource ids and force-mode definitions from `dt-bindings/mfd/qcom-rpm.h`. The transport dependency is `qcom_rpm_write()` from `linux/mfd/qcom_rpm.h`, always targeting `QCOM_RPM_ACTIVE_STATE`.

## Integration points

The OF match table binds `qcom,rpm-pm8018-regulators`, `qcom,rpm-pm8058-regulators`, `qcom,rpm-pm8901-regulators`, `qcom,rpm-pm8921-regulators`, and `qcom,rpm-smb208-regulators`. Each table entry exposes a regulator with `desc.of_match` equal to its short name, so board DT child nodes and supplies must align with those names. Registration happens at `subsys_initcall`, making the regulators available early to other platform devices.

## Risks

The request format is bitfield-heavy; a wrong mask, shift, request length, or resource id can silently send invalid RPM data. `rpm_reg_write()` warns and rejects values outside a field, but DT errors can still prevent probe through parse failures. Voltage changes while disabled are cached, so missing or invalid initial constraints can leave `uV` at zero until a valid set path runs. Frequency is mandatory for hardware templates with a frequency bitfield, and only exact table values are accepted. Some force modes are only valid on templates that explicitly set capability flags.

## Test/build signals

Build coverage requires the Qualcomm RPM MFD and regulator framework symbols. Probe-time signals include failure to retrieve the parent RPM handle, OF match failures, invalid DT properties, and regulator registration errors. Runtime testing should cover mV and uV voltage regulators, switch enable-state regulators, set-load clamping, DT force-mode parsing, and frequency parsing for SMPS/NCP style regulators.
