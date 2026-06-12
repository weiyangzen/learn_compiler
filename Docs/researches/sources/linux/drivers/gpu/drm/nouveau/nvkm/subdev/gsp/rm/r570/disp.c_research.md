# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/disp.c

## Purpose
Implements the r570 display RM API adapter for display static info, connector state, backlight, DP capabilities/link rates, pushbuffer programming, and DMA channel allocation.

## Important APIs/data structures
Exports `r570_disp` as `struct nvkm_rm_api_disp`. Uses display payloads from `nvrm/disp.h`, including static info, supported/connect/active controls, backlight brightness, DP caps/indexed rates, display channel pushbuffer, and `NV50VAIO_CHANNELDMA_ALLOCATION_PARAMETERS`.

## Control flow
Display operations allocate control payloads under `disp->rm.objcom` or the internal subdevice object, fill display/head/SOR/channel fields, push/read/write the RM control, and copy returned values into Nouveau structures. Pushbuffer setup maps Nouveau memory targets to RM address spaces/apertures. DMA channel allocation uses `(oclass << 16) | inst` handles.

## Dependencies
Depends on `<rm/rm.h>`, display engine/output structures, `nvhw/drf.h`, `nvrm/disp.h`, and GSP RM control/allocation helpers.

## Integration points
The API table is consumed by Nouveau display code. It uses `gsp->internal.device.subdevice` for internal controls and `disp->rm.objcom` for display object controls.

## Risks
Memory target to aperture mapping must be exact for pushbuffers. DP indexed rate table bounds are guarded by `WARN_ON`, but incorrect DPCD indices or rate conversion can misprogram link training. Backlight and display masks assume `BIT(display_id)` semantics.

## Test/build signals
Build signal is successful r570 display compilation. Runtime signals include populated window mask/count, correct supported/connected/active display IDs, working backlight controls, DP caps translation, and successful display channel allocation.
