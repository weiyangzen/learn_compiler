# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/volt/priv.h

## Purpose
Defines the private voltage function table and shared GPIO/PWM helper declarations.

## Important APIs and Data Structures
- Macros/constants: `__NVKM_VOLT_PRIV_H__`, `nvkm_volt`.
- Struct types referenced or declared: `nvkm_volt`, `nvkm_volt_func`, `nvkm_device`.
- Function declarations/entry contracts are provided through the private subsystem header text.

## Control Flow
- This header is primarily a compile-time contract: included C files consume the function-table types, helper declarations, macros, and register constants it defines.
- There is no runtime branch body here; control flow is indirect through callbacks or constants declared in the header.

## Dependencies
- Includes visible in this file: `subdev/volt.h`.
- Depends on Nouveau voltage, BIOS voltage-map/VID data, GPIO/PWM/regulator helpers, and register accessors according to the backend.

## Integration Points
- Integrates with Nouveau power management by translating requested voltage levels into hardware-specific VID, PWM, GPIO, or regulator operations.
- BIOS-derived tables and chip-specific constructors decide the valid voltage range and backend behavior.

## Risks
- Voltage code directly affects hardware stability; wrong VID mapping, CVB calculation, or regulator/PWM programming can undervolt or overvolt the GPU.
- BIOS table formats and chip-specific coefficient tables make fallback behavior and range checks important.

## Test and Build Signals
- Build signal is successful compilation of all listed source files that include or rely on this private contract.
- Interface signal is that callback-table initializers still match the declared structure fields.
