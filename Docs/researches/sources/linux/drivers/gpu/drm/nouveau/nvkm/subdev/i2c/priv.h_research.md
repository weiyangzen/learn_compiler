# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/priv.h

## Purpose
Declares the private I2C subdev contract, including the generation function table used by `base.c` and generation descriptor files.

## Important APIs/Data Structures
Defines the `nvkm_i2c` container macro, declares `nvkm_i2c_new_`, and defines `struct nvkm_i2c_func` with AUX count, pad factory hooks, AUX status/mask hooks, and optional autodpcd support. It also declares G94 and GK104 AUX status/mask helpers.

## Control Flow
The header is declarative. Generation files fill `nvkm_i2c_func`; `base.c` consumes the table during construction, interrupt handling, and autodpcd dispatch.

## Dependencies
Includes public `subdev/i2c.h` and is consumed by local implementation files only.

## Integration Points
Private glue between the public I2C subdev API and all generation-specific implementations in this directory.

## Risks
Hook semantics are broad; changing fields affects construction, IRQ delivery, and DP autodpcd across all generations. Missing hooks must be represented by `NULL` and handled by base code.

## Test/Build Signals
Compile coverage across every generation descriptor validates the interface. Runtime validation is proper construction and interrupt behavior for each GPU family.
