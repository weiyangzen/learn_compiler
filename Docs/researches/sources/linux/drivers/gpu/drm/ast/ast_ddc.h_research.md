# Research: sources/linux/drivers/gpu/drm/ast/ast_ddc.h

## Purpose
`ast_ddc.h` declares the AST DDC adapter creation entry point.

## Important APIs/Data Structures
- Forward declarations cover `struct ast_device` and `struct i2c_adapter`.
- `ast_ddc_create(struct ast_device *ast)` returns the bit-banged I2C adapter or an error pointer.

## Control Flow
There is no control flow in this header.

## Dependencies
The implementation depends on Linux I2C and DRM managed-resource APIs, but the header keeps users decoupled from those definitions through forward declarations.

## Integration Points
Connector/output code can call `ast_ddc_create()` to obtain an adapter for EDID/DDC operations.

## Risks
The returned pointer uses the kernel error-pointer convention, so callers must check `IS_ERR()` before use.

## Test/Build Signals
Build AST with I2C and I2C_ALGOBIT enabled. Runtime tests should confirm adapter registration and EDID reads over VGA DDC.
