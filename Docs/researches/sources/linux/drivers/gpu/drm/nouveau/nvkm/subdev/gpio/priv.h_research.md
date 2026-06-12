# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/priv.h

## Purpose
`priv.h` defines the private GPIO function-table contract shared by the common GPIO layer and generation-specific register implementations.

## Important APIs/Data Structures
`struct nvkm_gpio_func` contains line count, optional `reset`, required `drive` and `sense`, and interrupt status/mask hooks. The header declares common constructor `nvkm_gpio_new_` and shared helpers for NV50, G94, and GF119-style implementations.

## Control Flow
There is no executable flow. Constructors install an `nvkm_gpio_func`; common GPIO APIs dispatch through it.

## Dependencies
It depends on `<subdev/gpio.h>` and the public GPIO object definitions.

## Integration Points
It is the private ABI between `base.c` and chip files such as `nv10.c`, `nv50.c`, `g94.c`, `gf119.c`, `gk104.c`, and `ga102.c`.

## Risks
Function-table omissions cause null callback calls in common paths. Incorrect line counts affect event masks and interrupt iteration.

## Test/Build Signals
Build signal is successful compilation of all GPIO variants. Runtime signals are correct line drive/sense behavior and interrupt delivery.
