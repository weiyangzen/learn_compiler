# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/sor907d.c

## Purpose
`sor907d.c` implements GF110-era SOR control and capability reporting. It moves pixel-depth and polarity handling into head/output-resource programming and reads capabilities from the core notifier buffer.

## Important APIs/data structures
It publishes `const struct nv50_outp_func sor907d`. The control callback writes the supplied SOR control word directly; the caps callback reads DP interlace capability from `disp->sync`.

## Control flow
`sor907d_ctrl()` waits for push space and emits `NV907D SOR_SET_CONTROL(or)`. `sor907d_get_caps()` reads a notifier capability field at an offset derived from the OR index and stores the DP interlace bit into `outp->caps`.

## Dependencies
It depends on `core.h`, NVIF class/push helpers, `cl907d`, and `nouveau_bo.h` for notifier BO access.

## Integration points
Called through `core->func->sor` by `disp.c` SOR enable/disable paths. It pairs with head907d-style `or` programming, where pixel depth and sync polarity are carried by head methods.

## Risks
Capability reading assumes `core->func->caps_init()` or equivalent notifier setup populated `disp->sync`. Incorrect offsets would report wrong DP interlace support.

## Test/build signals
Build validates NV907D notifier field macros. Runtime signals include accurate DP interlace capability logging and SOR control updates without depth/polarity duplication.
