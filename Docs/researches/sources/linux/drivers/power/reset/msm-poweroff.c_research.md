# Research: sources/linux/drivers/power/reset/msm-poweroff.c

## Purpose
Provides legacy Qualcomm MSM poweroff/restart support by programming Qualcomm power-management registers.

## Important APIs/Data Structures
The file centers on `msm_restart_prepare`/poweroff-style callbacks and the platform initialization that installs global restart/poweroff hooks for MSM systems.

## Control Flow
On initialization, the driver maps the relevant Qualcomm restart/power-management register area and assigns handlers. Poweroff or restart writes the required command value and waits for the PMIC/SoC to act.

## Dependencies
Depends on `ARCH_QCOM`, MMIO access, Qualcomm platform register definitions encoded locally, and global reboot/poweroff hooks.

## Integration Points
Selected by `POWER_RESET_MSM`; it provides older Qualcomm restart/poweroff integration separate from the newer SPMI PON reboot-mode driver.

## Risks
Legacy global-hook ownership can conflict with other Qualcomm reset providers. Register addresses and magic values are SoC-specific. If the PMIC side is not configured, writes may not power off the board.

## Test/Build Signals
Build under `ARCH_QCOM`. Runtime tests should verify mapped resources, restart and poweroff behavior on supported MSM targets, and coexistence with other Qualcomm power/reset drivers.
