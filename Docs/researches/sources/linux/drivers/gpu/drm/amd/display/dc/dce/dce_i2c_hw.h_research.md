# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h

## Purpose
Defines the DCE hardware I2C engine ABI: status/action enums, generation constants, register/mask/shift structures, engine state, constructors, and submission/acquisition prototypes.

## Important APIs/data structures
- `enum dc_i2c_status`, `enum i2c_channel_operation_result`, and `enum dce_i2c_transaction_action` model arbitration, operation status, and I2C/AUX-style transaction actions.
- `struct dce_i2c_registers`, `struct dce_i2c_shift`, and `struct dce_i2c_mask` hold register metadata.
- `struct i2c_request_transaction_data` is the internal transaction request format.
- `struct dce_i2c_hw` tracks active DDC, transaction/buffer usage, reference clock, engine id, timing limits, and register metadata.
- Public functions construct generation-specific engines, acquire an engine, and submit commands.

## Control flow
The header has no executable flow. It supplies the data layout and constants consumed by `dce_i2c_hw.c` to choose timing, buffer limits, reset behavior, and register fields by ASIC generation.

## Dependencies
Depends on display core/DDC types supplied by includers and generated register macros such as `SR`, `SRI`, and field suffix definitions. DCN30/DCN35/DCN401 macro lists add memory power and clock-enable fields.

## Integration points
Resource files expand `I2C_HW_ENGINE_COMMON_REG_LIST*` and `I2C_COMMON_MASK_SH_LIST*` to instantiate hardware engines. `dce_i2c.c` includes this header to try hardware submission before software fallback.

## Risks
Enum values are used both as driver states and register-status comparisons; changes must preserve hardware expectations. Register macro selection must match ASIC generation, especially for optional fields such as send-reset length, memory power, and clock enable. The buffer-size constants drive overflow checks in the implementation.

## Test/build signals
Compile-time validation comes from resource files expanding the selected I2C register/mask lists. Runtime signals are successful engine acquisition, correct speed/timing setup, and working DDC transactions across DCE100, DCE112, DCN1, and DCN2-style configurations.
