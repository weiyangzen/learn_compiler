# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dm_services.h

## Purpose
This header declares external services that Display Core uses for register access, interrupt registration, DMUB lifecycle and command execution, register sequence batching, PowerPlay interactions, ACPI brightness, DMCU, timing/logging, SMU tracing, DTN logging, and VRR capability checks.

## Important APIs/data structures
- Register services: `dm_read_reg_func()`, `dm_write_reg_func()`, index-register helpers, field get/set helpers, generic register set/update/wait, and SOC15-specific macros.
- Interrupt and DMUB services: `dm_register_interrupt()`, `dc_dmub_srv_create()`, `dc_dmub_srv_destroy()`, `dm_execute_dmub_cmd()`, and `dm_execute_dmub_cmd_list()`.
- PowerPlay services: clock-level queries, watermark notification, `dm_pp_get_funcs()`, display requirement application, power-level and voltage clock requests, and static clock queries.
- Timing/logging services: `dm_get_timestamp()`, elapsed-time calculation, perf trace macros, SMU trace macros, and DTN log buffer helpers.
- Platform services: ACPI brightness caps, DMCU pipe setup, PHY transition processing, and `dc_supports_vrr()`.

## Control flow
This header is mostly declarations and inline/macros. Register macros wrap lower-level service functions while automatically passing `__func__` for diagnostics. Field helpers transform mask/shift pairs into values. Power and DMUB calls flow from DC into platform/firmware layers and return booleans or service objects.

## Dependencies
It includes `dm_services_types.h`, `logger_interface.h`, and `link_service_types.h`, and relies on DC context, CGS, DCE base register constants, DMUB command types, and PowerPlay type definitions. It forward-declares DMUB service objects and command unions.

## Integration points
This is a central service boundary for Display Core. Hardware blocks use register helpers; power and bandwidth code uses PP/SMU hooks; firmware-mediated features use DMUB helpers; logging and trace points use the timestamp and trace APIs.

## Risks
Register helper macros depend on correct masks, shifts, SOC15 base indices, and context objects. Variadic generic register functions can hide argument-order mistakes until runtime. The header mixes low-level MMIO access and high-level platform policy, so changes can have broad build impact.

## Test/build signals
Build signals include successful compilation of all register macro users and platform implementations. Runtime signals include correct MMIO reads/writes, register wait timeout behavior, DMUB command completion, PP clock/watermark responses, SMU trace coverage, and VRR capability decisions.
