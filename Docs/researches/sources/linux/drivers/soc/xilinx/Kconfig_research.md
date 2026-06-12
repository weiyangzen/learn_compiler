# Research: sources/linux/drivers/soc/xilinx/Kconfig

## Purpose
Defines Xilinx SoC driver options for ZynqMP power management and the Xilinx event-management driver.

## Important APIs/Data Structures
Defines `CONFIG_ZYNQMP_POWER` and `CONFIG_XLNX_EVENT_MANAGER`. `ZYNQMP_POWER` selects `MAILBOX` and `ZYNQMP_IPI_MBOX`; `XLNX_EVENT_MANAGER` depends on `ZYNQMP_FIRMWARE`.

## Control Flow
Kconfig exposes both options under "Xilinx SoC drivers". `ZYNQMP_POWER` defaults to yes when its dependencies are met, while `XLNX_EVENT_MANAGER` defaults to `ZYNQMP_FIRMWARE`. The local Makefile maps enabled symbols to objects.

## Dependencies
`ZYNQMP_POWER` depends on `PM && ZYNQMP_FIRMWARE`; `XLNX_EVENT_MANAGER` depends on `ZYNQMP_FIRMWARE`.

## Integration Points
Controls build inclusion for `zynqmp_power.o` and `xlnx_event_manager.o`, both of which communicate with Xilinx firmware.

## Risks
The ZynqMP help text contains a typo in "ZyqnMP". Defaults can enable firmware-facing drivers automatically whenever firmware support is present, so unsupported firmware versions must be rejected at runtime by the drivers.

## Test/Build Signals
Build with `CONFIG_ZYNQMP_FIRMWARE=y` and verify `CONFIG_XLNX_EVENT_MANAGER` defaults on; enabling `CONFIG_ZYNQMP_POWER` should also select mailbox dependencies.
