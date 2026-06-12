# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/xtensa.c

## Purpose
- Implements the generic Xtensa engine helper used by nouveau video engines, including context binding, init/fini sequencing, interrupt reporting, and object class exposure.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_xtensa_oclass_get`, `nvkm_xtensa_cclass_bind`, `nvkm_xtensa_intr`, `nvkm_xtensa_fini`, `nvkm_xtensa_init`, `nvkm_xtensa_new_`.
- Important tables/data include `nvkm_xtensa_cclass`, `nvkm_xtensa`.

## Control Flow
- Object class lookup exposes the engine class, bind writes context address fields into a GPU object, and init/fini programs Xtensa control registers.
- Interrupt handling decodes status bits, reports them, and acknowledges the engine interrupt register.

## Dependencies
- Includes `engine/xtensa.h`, `core/gpuobj.h`, `engine/fifo.h`.

## Integration Points
- The VP implementation is a thin consumer of the generic Xtensa engine helper.
- FIFO class binding and interrupt handling are shared with other Xtensa-backed video engines.

## Risks
- This file is mostly glue, so incorrect class or FIFO constants may compile but route objects to the wrong engine.
- Interrupt and init/fini behavior depends on shared NVKM engine contracts.

## Test/Build Signals
- Build should compile this object with the surrounding nouveau NVKM configuration.
- Runtime validation depends on the engine/subdevice path that installs this helper.
