# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_dio.c

## Purpose
This file implements the base DCN10 DIO block memory-power control and construction.

## Important APIs/Data Structures
`dcn10_dio_construct` initializes `struct dcn10_dio`. `dcn10_dio_mem_pwr_ctrl` is installed as `struct dio_funcs.mem_pwr_ctrl`.

## Control Flow
Memory-power control writes zero to `DIO_MEM_PWR_CTRL`, documented as powering AFMT HDMI memory. If `enable_i2c_light_sleep` is true, it then sets `I2C_LIGHT_SLEEP_FORCE`. Construction binds context, function table, and register metadata.

## Dependencies
The implementation includes `dc_hw_types.h`, `dm_services.h`, `reg_helper.h`, and `dcn10_dio.h`. Register writes use `REG_WRITE` and `REG_UPDATE`.

## Integration Points
The generic `struct dio` interface calls this memory-power hook from display-core power-management paths. Register metadata comes from ASIC resource construction.

## Risks
The initial zero write clears the full memory-power control register, so adding unrelated bits to the same register would require auditing. The function name parameter is phrased as I2C light sleep, but the first write also affects AFMT HDMI memory power.

## Test/Build Signals
Compile requires `DIO_MEM_PWR_CTRL` and `I2C_LIGHT_SLEEP_FORCE` metadata. Runtime validation should observe AFMT HDMI memory powered and optional I2C light-sleep force when requested.
