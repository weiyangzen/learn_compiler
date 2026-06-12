# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_dio.h

## Purpose
This header defines the DCN10 DIO object and its memory-power register metadata.

## Important APIs/Data Structures
`DIO_REG_LIST_DCN10` lists `DIO_MEM_PWR_CTRL`. `struct dcn_dio_registers`, `struct dcn_dio_shift`, and `struct dcn_dio_mask` describe the single register and `I2C_LIGHT_SLEEP_FORCE` field. `struct dcn10_dio` embeds `struct dio base`.

## Control Flow
There is no runtime control flow. The header provides object layout and constructor declaration.

## Dependencies
It includes `dio.h` for the generic DIO base type and function-table definition. It expects `container_of` and register macros to be available from the kernel/display include environment.

## Integration Points
Resource code creates `dcn10_dio` with `dcn10_dio_construct`, then power-management paths use the generic `dio` interface.

## Risks
The register surface is intentionally small; future DIO memory-power fields need explicit expansion here. Any mismatch in field width or mask affects only runtime register programming, not the type system.

## Test/Build Signals
Build validation should catch missing register definitions. Runtime validation is limited to memory-power/light-sleep behavior through `mem_pwr_ctrl`.
