# Research: sources/linux/drivers/reset/sti/reset-stih407.c

## Purpose
Defines STiH407 reset and powerdown channel tables, then registers them through the shared syscfg reset implementation.

## Important APIs/Data Structures
Uses `struct syscfg_reset_channel_data` arrays for powerdowns, soft resets, and PicoPHY resets. `struct syscfg_reset_controller_data` instances configure wait-for-ack and active-low behavior per controller.

## Control Flow
The file has descriptor setup plus an `arch_initcall()` that registers a platform driver. Probe is delegated to `syscfg_reset_probe()`, which consumes the match data. Powerdown channels wait for ack bits; softreset channels are active-low and have no ack; PicoPHY resets are active-high with no ack.

## Dependencies
Depends on OF platform registration, STiH407 reset binding IDs, and the local `reset-syscfg` helper.

## Integration Points
Compatible strings are `st,stih407-powerdown`, `st,stih407-softreset`, and `st,stih407-picophyreset`. Channel descriptors refer to syscon compatibles such as `st,stih407-core-syscfg`, `st,stih407-sbc-reg-syscfg`, and `st,stih407-lpm-syscfg`.

## Risks
Descriptor errors can target wrong syscfg bits. Powerdown operations can time out if ack bits do not follow control bits. The driver registers early via `arch_initcall`, so syscon availability at that point matters.

## Test/Build Signals
Build requires STiH407 reset binding IDs and the syscfg helper. Runtime signals are platform driver registration, syscfg regmap lookup by compatible, and successful ack polling for powerdown channels.
