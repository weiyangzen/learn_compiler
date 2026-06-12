# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.h

## Purpose
Declares the private MXMS parser interface shared by MXM base and NV50 sanitization code.

## Important APIs/Data Structures
Defines `struct mxms_odev` with output type, connector type, DDC port, and digital connector fields. Declares all MXMS parsing, validation, iteration, and output-device decode helpers.

## Control Flow
No runtime control flow is implemented. Including files call the declared helpers to validate MXMS data and iterate selected descriptor types.

## Dependencies
Includes `priv.h`, so users get `struct nvkm_mxm` and MXM private state definitions.

## Integration Points
Bridges `mxms.c` implementation with `base.c` and `nv50.c`.

## Risks
Because this is a private header, signature drift must stay synchronized with all MXM C files. The callback signature exposes raw descriptor pointers that callers can mutate.

## Test/Build Signals
Compilation of `base.o`, `mxms.o`, and `nv50.o` validates declarations. Runtime behavior is covered through MXMS parsing and DCB sanitization paths.
