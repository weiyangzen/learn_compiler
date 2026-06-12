# Research: sources/linux/include/soc/qcom/spm.h

## Purpose
This header declares the Qualcomm Subsystem Power Manager low-power mode interface. It gives CPU or subsystem idle code a common enum for sleep modes and a setter for driver-specific SPM data.

## Important APIs/Data Structures
`enum pm_sleep_mode` defines `PM_SLEEP_MODE_STBY`, `PM_SLEEP_MODE_RET`, `PM_SLEEP_MODE_SPC`, `PM_SLEEP_MODE_PC`, and `PM_SLEEP_MODE_NR`. `struct spm_driver_data` is opaque. `spm_set_low_power_mode()` programs the selected sleep mode for a given driver-data instance.

## Control Flow
Power-management code chooses a sleep mode, passes the relevant `spm_driver_data` to `spm_set_low_power_mode()`, and the implementation handles hardware programming elsewhere.

## Dependencies
The header is self-contained except for standard kernel type availability. It has no direct includes.

## Integration Points
It integrates with Qualcomm CPU idle, suspend, or SoC power-management code that owns `struct spm_driver_data` instances. The enum provides a shared vocabulary for standby, retention, standalone power collapse, and power collapse modes.

## Risks
The enum values are ABI-like within the driver stack; changing their order would affect callers and implementations. Passing the wrong driver-data pointer or mode can cause invalid low-power programming.

## Test/Build Signals
Build signals are SPM users linking against `spm_set_low_power_mode()`. Runtime signals include successful idle/suspend entry and exit for each supported mode, no wake failures, and correct residency behavior.
