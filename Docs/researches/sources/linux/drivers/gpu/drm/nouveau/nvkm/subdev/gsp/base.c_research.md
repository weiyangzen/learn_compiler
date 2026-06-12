# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/base.c

## Purpose
`base.c` implements common GSP subdevice lifecycle, firmware selection, firmware cleanup, interrupt lookup helpers, and RM context allocation during construction.

## Important APIs/Data Structures
`nvkm_gsp_intr_nonstall` and `nvkm_gsp_intr_stall` resolve interrupt vectors by subdevice type/instance. `nvkm_gsp_load_fw` builds GSP firmware names. `nvkm_gsp_new_` allocates `struct nvkm_gsp`, selects a firmware interface with `nvkm_firmware_load`, installs `gsp->func`, optionally allocates `gsp->rm`, and constructs the Falcon.

## Control Flow
Subdevice `oneinit`, `init`, and `fini` simply check for function-table callbacks and dispatch. `fini` skips shutdown when GSP is not running. Destruction runs chip/RM cleanup, tears down the Falcon, and frees RM state. Firmware cleanup releases all booter, bootloader, FMC, and RM firmware pointers.

## Dependencies
It depends on the private GSP interface, NVKM firmware loader, Falcon construction, subdevice lifecycle, and RM metadata from selected firmware interfaces.

## Integration Points
It is the common entry used by chip constructors such as GV100, GA100, GA102, AD102, GH100, GB100, and GB202.

## Risks
Firmware selection failure aborts GSP construction. RM allocation assumes `fwif->func->rm.gpu`, `fwif->rm->wpr`, and `fwif->rm->api` are coherent. Interrupt lookup returns `-ENOENT` or `-EINVAL`, so callers must handle missing vectors.

## Test/Build Signals
Runtime signals are successful "Gsp" firmware selection, optional RM version logging, Falcon construction at `0x110000`, and lifecycle callbacks returning zero.
