# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/dio.h

## Purpose
`dio.h` defines a small Display I/O abstraction for DIO-level memory power control. In this source snapshot it exposes only the function needed to control I2C light-sleep related memory power behavior.

## Important APIs/data structures
`struct dio_funcs` contains `mem_pwr_ctrl(struct dio *dio, bool enable_i2c_light_sleep)`. `struct dio` stores the function table and DC context.

## Control flow
Power-management or HW sequencing code calls `mem_pwr_ctrl` to enable or disable DIO memory power behavior, especially around I2C light sleep. The abstraction leaves concrete register programming to ASIC-specific implementations.

## Dependencies
The header includes `dc_types.h` and forward-declares `dc_context` and `dio`.

## Integration points
`resource_pool` includes a `struct dio *dio`. DCCG/HWSS/link flows can coordinate DIO memory power with link/AUX/I2C behavior and clock-gating decisions.

## Risks
The interface is intentionally narrow. If callers assume a non-null `dio` or vtable on hardware that does not implement it, null-pointer failures are possible. Incorrect light-sleep control could break I2C/DDC transactions during low-power states.

## Test/build signals
Build signals are concrete DIO implementations where supported. Runtime signals include reliable DDC/AUX/I2C behavior across low-power transitions and no display I/O access failures when memory power controls are toggled.
