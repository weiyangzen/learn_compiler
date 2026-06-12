# Research: sources/linux/drivers/pinctrl/cix/pinctrl-sky1.c

## Purpose

This file supplies the Cix Sky1 SoC pin descriptor tables and the platform-driver glue for the Sky1 pin controller. It distinguishes the main Sky1 controller from the S5 controller with two `of_device_id` entries and passes the selected `sky1_pinctrl_soc_info` into the shared Sky1 base probe.

## Important APIs/Data Structures

The important static data is a large set of per-pin function group arrays, `sky1_pinctrl_s5_pads`, `sky1_pinctrl_pads`, `sky1_pinctrl_s5_info`, and `sky1_pinctrl_info`. Each pad entry is built with `SKY_PINFUNCTION(PINCTRL_PIN(...), ...)`, binding a numeric pin and name to the array of supported function names.

The runtime-facing APIs in this file are `sky1_pinctrl_probe()`, `sky1_pinctrl_suspend()`, `sky1_pinctrl_resume()`, the `sky1_pinctrl_driver`, and `sky1_pinctrl_init()`.

## Control Flow

At `arch_initcall`, `sky1_pinctrl_init()` registers the platform driver. Probe obtains match data from the device tree compatible string and calls `sky1_base_pinctrl_probe(pdev, pinctrl_info)`. Suspend and resume recover `struct sky1_pinctrl` from device driver data and force the controller hog sleep/default states through the generic pinctrl core.

## Dependencies

This file depends on Linux platform-driver, device-tree match-data, PM, module metadata, and pinctrl core APIs such as `pinctrl_force_sleep()` and `pinctrl_force_default()`. The implementation of `sky1_base_pinctrl_probe()` is outside this file and is only declared by the paired header in this work item.

## Integration Points

Device-tree compatibles are `cix,sky1-pinctrl-s5` and `cix,sky1-pinctrl`. The base probe consumes the static pad tables and likely creates pinctrl groups/functions from them. System sleep integrates via `SET_LATE_SYSTEM_SLEEP_PM_OPS`.

## Risks

The file is table-heavy, so wrong pin numbers, names, or function-array membership would produce silent board-level mux failures. Several function group arrays are empty, which may be intentional for fixed-purpose pins but should be checked against binding expectations. The base probe is not visible in this subset, so error handling after table ingestion cannot be verified here.

## Test/Build Signals

Build coverage should include the Cix pinctrl object that owns this file and confirm the external `sky1_base_pinctrl_probe()` symbol links. Runtime signals are successful probe for the two compatible strings, pin names visible through pinctrl debugfs, and successful default/sleep state transitions during suspend/resume.
