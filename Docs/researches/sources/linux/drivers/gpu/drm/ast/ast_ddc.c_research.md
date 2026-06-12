# Research: sources/linux/drivers/gpu/drm/ast/ast_ddc.c

## Purpose
`ast_ddc.c` implements a bit-banged I2C/DDC bus over AST VGA indexed registers for monitor EDID access.

## Important APIs/Data Structures
- `struct ast_ddc` stores the AST device, `i2c_algo_bit_data`, and `i2c_adapter`.
- SDA/SCL setters manipulate bits in VGA CRTC register `0xb7`.
- SDA/SCL getters sample stable input bits with repeated reads.
- `ast_ddc_create()` allocates, configures, registers, and DRM-manages the adapter.

## Control Flow
DDC creation allocates state, fills bit-bang callbacks/timing, registers the I2C bus, and registers a DRM-managed cleanup action. Transfers lock `ast->modeset_lock` before register access and unlock afterward to avoid racing modesets.

## Dependencies
It depends on `i2c-algo-bit`, I2C core, DRM managed allocation/action helpers, and AST register helpers.

## Integration Points
AST connector code uses the adapter to read EDID. The lock integration coordinates with `ast_mode.c` atomic commit tail, which also protects modeset register access.

## Risks
The setter loops spin up to `0x10000` iterations waiting for register reflection. Timing problems can cause slow or failed EDID reads. Locking is necessary because the same indexed registers are shared with modesetting.

## Test/Build Signals
Verify I2C adapter registration, EDID read success on VGA, failure handling with disconnected displays, and absence of register races during concurrent mode probes and commits.
