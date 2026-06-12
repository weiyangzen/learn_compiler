# Research: sources/linux/drivers/thermal/khadas_mcu_fan.c

## Purpose
`khadas_mcu_fan.c` exposes a fan controlled by a Khadas MCU as a thermal cooling device. It lets the thermal framework set a discrete fan level from 0 to 3 through the parent MCU regmap.

## Important APIs and Data Structures
`struct khadas_mcu_fan_ctx` stores the parent `struct khadas_mcu`, current fan level, and cooling device. `khadas_mcu_fan_set_level()` writes `KHADAS_MCU_CMD_FAN_STATUS_CTRL_REG`. The cooling operations implement `get_max_state`, `get_cur_state`, and `set_cur_state` over the thermal cooling device API.

## Control Flow
Probe gets parent driver data, allocates context, registers an OF cooling device named `khadas-mcu-fan`, and stores the context. State changes validate the requested level, skip duplicate writes, write the MCU command register, and update cached state. Shutdown forces level 0. Suspend writes level 0 but preserves the cached target; resume reapplies it.

## Dependencies
The driver depends on the Khadas MCU MFD interface, regmap, platform device IDs, PM sleep callbacks, and thermal cooling device registration.

## Integration Points
The parent MCU device supplies the regmap and OF node. Thermal bindings can attach this cooling device to trip points. The driver is matched as the child platform device `khadas-mcu-fan-ctrl`.

## Risks
The cached `level` is only updated after successful writes, so regmap failures leave thermal state unchanged. Suspend deliberately stops the fan while keeping the previous level for resume, which may be inappropriate if suspend thermal policy expects active cooling. No locking protects concurrent cooling state updates, relying on thermal framework serialization and regmap safety.

## Test and Build Signals
Build coverage requires the Khadas MCU headers, regmap, and thermal framework. Runtime success is visible as a cooling device with max state 3 and fan-level changes reflected through MCU behavior. Failure signals include cooling-device registration errors and regmap write failures during set, suspend, resume, or shutdown.
