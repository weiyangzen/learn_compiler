# Research: sources/linux/drivers/slimbus/Makefile

## Purpose
Defines the SLIMbus framework object composition and optional controller driver build.

## Important APIs/Data Structures
Builds `slimbus.o` from `core.o messaging.o sched.o stream.o` when `CONFIG_SLIMBUS` is enabled. Builds `slim-qcom-ngd-ctrl.o` from `qcom-ngd-ctrl.o` when `CONFIG_SLIM_QCOM_NGD_CTRL` is enabled.

## Control Flow
There is no runtime control flow. Kbuild links the framework multi-object and controller multi-object according to Kconfig.

## Dependencies
Depends on `CONFIG_SLIMBUS` and `CONFIG_SLIM_QCOM_NGD_CTRL`. This report is scoped to the listed files, so `sched.o`, `stream.o`, and `qcom-ngd-ctrl.o` are noted only as build integration targets.

## Integration Points
Combines framework core, messaging, scheduling, and stream support into one module/object named `slimbus`. Controller objects link separately and use exported framework APIs.

## Risks
`core.c` and `messaging.c` are only part of the framework; omitting `sched.o` or `stream.o` from the build would likely break symbols used by controllers or clients. Optional controller build requires dependencies declared in Kconfig.

## Test/Build Signals
Build `CONFIG_SLIMBUS=y/m` to link the framework multi-object, then enable `CONFIG_SLIM_QCOM_NGD_CTRL` to verify the controller object links against framework exports.
