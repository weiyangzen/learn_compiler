# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/priv.h

## Purpose
Defines private MXM subdevice state and constructor prototypes for the MXM implementation files.

## Important APIs/Data Structures
Defines `nvkm_mxm(p)` container macro, `MXM_SANITISE_DCB`, `struct nvkm_mxm`, and `nvkm_mxm_new_`. The structure holds the embedded subdev, action flags, and MXMS blob pointer.

## Control Flow
No runtime control flow is present. The macro and structure are used by constructors and parsers to access shared MXM state.

## Dependencies
Includes public `<subdev/mxm.h>` for forward declarations and public subsystem types.

## Integration Points
Included by `mxms.h`, which makes this private state visible to all MXM C files in this subset.

## Risks
The MXMS pointer lifetime is owned by the MXM subdevice; missing destructor cleanup is a point to verify outside this file. Action flags must remain in sync with consumers.

## Test/Build Signals
Compilation of MXM objects validates the private interface. Runtime signals are indirect through successful MXM construction and DCB sanitization.
