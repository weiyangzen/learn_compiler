# Research: sources/linux/drivers/reset/sti/reset-syscfg.c

## Purpose
Implements a reusable ST syscfg regmap-field reset controller for reset descriptors supplied as platform-driver match data.

## Important APIs/Data Structures
`struct syscfg_reset_channel` stores reset and optional ack `regmap_field`s. `struct syscfg_reset_controller` embeds `reset_controller_dev`, active-low polarity, and a flexible array of channels.

## Control Flow
`syscfg_reset_probe()` gets match data and calls `syscfg_reset_controller_register()`. Registration allocates the controller, looks up each syscon regmap by compatible string, allocates reset and optional ack fields, and registers the controller. Assert/deassert write the reset field with polarity adjustment and optionally poll the ack field for up to one second. Reset pulses assert then deassert. Status reads ack if present, otherwise reset.

## Dependencies
Depends on syscon/regmap-field APIs, platform devices, OF/device match data, polling helpers, and reset-controller core.

## Integration Points
`reset-stih407.c` supplies all descriptor data and uses this file as its probe implementation. The helper is local to the STI directory.

## Risks
`reset_controller_register()` is not devm-managed and there is no remove path in this helper. Ack polling can fail if the status bit is not wired or if polarity is misdescribed.

## Test/Build Signals
Build validates regmap-field allocation and reset ops. Runtime checks should exercise ack and no-ack controllers, active-low status, and out-of-range ID handling.
