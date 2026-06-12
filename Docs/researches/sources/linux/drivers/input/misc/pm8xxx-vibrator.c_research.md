# Research: sources/linux/drivers/input/misc/pm8xxx-vibrator.c

## Purpose
This file implements a Qualcomm PM8xxx-family vibrator driver using the input force-feedback memless framework. It scales rumble speed into PMIC drive voltage/register fields and controls manual vibrator enable registers for several PMIC variants.

## Important APIs/Data Structures
`struct pm8xxx_regs` describes per-compatible register offsets, masks, shifts, optional upper drive register, manual enable mask, and whether drive values are expressed in hardware steps. `struct pm8xxx_vib` stores the FF input device, work item, regmap, register descriptor, resolved register addresses, requested speed, scaled level, active state, and cached drive register value.

## Control Flow
`pm8xxx_vib_probe()` allocates state and input with devm, gets the parent regmap, reads the base `reg` property, selects match data, computes enable/drive addresses, reads the drive register, forces manual mode, initializes cached state, creates an EV_FF/FF_RUMBLE memless input device, registers input, and stores driver data. `pm8xxx_vib_play_effect()` scales strong magnitude to an 8-bit speed, falling back to weak magnitude, and schedules work.

`pm8xxx_work_handler()` reads the current drive register, maps nonzero speed into the PMIC voltage range, updates active/level, and calls `pm8xxx_vib_set()`. `pm8xxx_vib_set()` writes the low and optional high drive fields and toggles the enable bit if present. Close cancels work and turns the motor off when active. Suspend always writes the off state.

## Dependencies
The driver depends on parent regmap access, OF match data, platform bus, input FF memless support, workqueues, and PM sleep helpers. Compatible strings include `qcom,pm8058-vib`, `qcom,pm8921-vib`, `qcom,pm8916-vib`, and `qcom,pmi632-vib`.

## Integration Points
Firmware supplies a PMIC child node with `reg` and a supported compatible string. User space controls `pm8xxx_vib_ffmemless` through FF_RUMBLE. Variant data maps the same FF interface to different PMIC register layouts.

## Risks
The level stored in `vib->level` is divided in-place when `drv_in_step` is true, so repeated calls rely on the worker recomputing the millivolt level before each set. Some suspend/off paths ignore regmap write failures. The weak magnitude is shifted differently than strong magnitude, affecting low-amplitude behavior. Correct behavior depends on match data matching the PMIC register layout.

## Test/Build Signals
Build hooks are `MODULE_DEVICE_TABLE(of, pm8xxx_vib_id_table)`, `MODULE_ALIAS("platform:pm8xxx_vib")`, and `module_platform_driver(pm8xxx_vib_driver)`. Testing should cover each compatible variant, drive register base resolution, manual-mode write, strong/weak magnitude scaling, zero stop, close cancellation, suspend off, and regmap failure paths.
