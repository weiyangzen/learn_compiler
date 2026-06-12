# Research: sources/linux/drivers/video/backlight/qcom-wled.c

## Purpose
This file implements Qualcomm PMIC WLED backlight support for WLED3, WLED4, and WLED5 hardware blocks. It configures boost/current/OVP/string settings from device tree, exposes a raw backlight, handles brightness updates, and manages short-circuit and over-voltage fault recovery.

## Important APIs and Data Structures
`struct wled` is the main runtime object: it stores regmap, control/sink base addresses, hardware version, brightness limits, IRQ state, mutex, delayed OVP work, configuration, and version-specific function pointers. `struct wled_config` holds parsed policy such as boost current, OVP threshold, switch frequency, enabled strings, CABC, modulator selection, external PFET, and auto-detection.

Configuration helpers use `struct wled_var_cfg`, `struct wled_u32_opts`, and `struct wled_bool_opts` to validate DT values against supported hardware encodings. Version-specific operations include `wled3_set_brightness()`, `wled4_set_brightness()`, `wled5_set_brightness()`, `wled3_sync_toggle()`, `wled5_mod_sync_toggle()`, `wled4_cabc_config()`, `wled5_cabc_config()`, `wled4_setup()`, and `wled5_setup()`.

## Control Flow
`wled_probe()` obtains the parent regmap, allocates `struct wled`, reads the OF match data version, initializes the mutex, calls `wled_configure()` to parse base addresses and properties, applies version-specific setup, initializes delayed OVP work, configures short and OVP IRQs, and registers the backlight device.

`wled_update_status()` serializes on `wled->lock`, writes brightness when nonzero, toggles the relevant sync path, enables or disables the module on zero/nonzero transitions, and records current brightness. Short IRQ handling disables the module, rate-counts faults, permanently disables WLED after repeated shorts, and otherwise re-enables after a delay. OVP handling may invoke auto string detection, which probes each configured string at low brightness, checks fault status, and rewrites sink configuration to only valid sinks.

## Dependencies
The driver depends on platform device probing, OF address/property parsing, regmap access from the parent PMIC device, backlight core, IRQ APIs, mutexes, delayed work, and kernel time helpers. It is matched by compatible strings including `qcom,pm8941-wled`, `qcom,pmi8950-wled`, `qcom,pmi8994-wled`, `qcom,pmi8998-wled`, `qcom,pm660l-wled`, `qcom,pm6150l-wled`, and `qcom,pm8150l-wled`.

## Integration Points
The driver integrates with Qualcomm PMIC MFD/regmap parents and display backlight consumers through the backlight class. DT supplies register offsets through `reg`, fault IRQ names `short` and `ovp`, and board electrical policy through `qcom,*` properties. Auto-detection and fault interrupts interact directly with hardware safety behavior.

## Risks
This is high-risk register programming: invalid DT current, OVP, string, or modulator settings can cause dim output, faults, or no output. Fault handlers and brightness updates share state, so the mutex is central to avoiding races. `wled_remove()` disables IRQs unconditionally from stored integers; invalid or already-disabled IRQ state should be reviewed. The source snapshot contains duplicated declarations/log lines in `wled_configure()` and WLED5 sync error logging, plus a suspicious inverted branch in `wled5_ovp_delay()` that assigns delay on read failure; these are build or behavior risks if not artifacts of the snapshot.

## Test and Build Signals
Build signals should include all compatible variants and warning-free compilation, especially around the duplicated local declaration. Runtime tests should cover WLED3/4/5 DT parsing, valid and invalid property values, brightness zero/nonzero transitions, short IRQ recovery limit, OVP IRQ auto-detection, missing IRQ names, CABC configuration, and max-brightness behavior for WLED5 12-bit versus 15-bit modes.
