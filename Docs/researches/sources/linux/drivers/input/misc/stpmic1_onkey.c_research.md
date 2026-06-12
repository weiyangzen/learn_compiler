# Research: sources/linux/drivers/input/misc/stpmic1_onkey.c

## Purpose
STPMIC1 ON key input driver. It reports ON-key press/release, configures PMIC power-off behavior, and supports wake from suspend.

## Important APIs/Data Structures
`struct stpmic1_onkey` stores input device and falling/rising IRQ numbers. Probe uses the parent `struct stpmic1` regmap to update `PKEY_TURNOFF_CR` and `PADS_PULL_CR` based on device properties.

## Control Flow
Probe obtains named IRQs `onkey-falling` and `onkey-rising`, parses optional `power-off-time-sec`, `st,onkey-clear-cc-flag`, and `st,onkey-pu-inactive`, writes PMIC configuration, allocates input, registers threaded IRQs, registers input, stores driver data, and enables wakeup. Falling IRQ reports `KEY_POWER` down and calls `pm_wakeup_event()`; rising IRQ reports release. Suspend/resume enable or disable wake on both IRQs.

## Dependencies
Depends on STPMIC1 MFD/regmap definitions, named IRQs, OF match `st,stpmic1-onkey`, and input/PM helpers.

## Integration Points
Integrates PMIC ON-key hardware configuration with Linux input and wakeup policy. Device-tree properties tune long-press power-off and pad behavior.

## Risks
`power-off-time-sec` accepts only 1-16 seconds; invalid firmware blocks probe. Wakeup enable errors are not checked. Misconfigured PMIC properties can change hardware power-off behavior beyond input reporting.

## Test/Build Signals
Build requires STPMIC1 headers. Runtime checks are register writes during probe, press/release input events, `pm_wakeup_event()` on press, and suspend wake from both edge IRQs.
