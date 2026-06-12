# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/priv.h

## Purpose
`priv.h` defines private FSP subdevice hooks used by common and chip-specific FSP code.

## Important APIs/Data Structures
`nvkm_fsp(p)` converts an `nvkm_subdev` pointer to `struct nvkm_fsp`. `struct nvkm_fsp_func` contains `wait_secure_boot` and a `cot` block describing certificate-of-trust version, hash/public-key/signature sizes, and the `boot_gsp_fmc` callback. The header declares `nvkm_fsp_new_`, `gh100_fsp_wait_secure_boot`, and `gh100_fsp_boot_gsp_fmc`.

## Control Flow
There is no direct flow. The function table is consumed by `base.c` during preinit and by exported boot/authentication helpers.

## Dependencies
It depends on `<subdev/fsp.h>` and on shared `struct nvkm_fsp` definitions.

## Integration Points
It is the contract between common FSP lifecycle code and chip implementations in `gh100.c`, `gb100.c`, and `gb202.c`.

## Risks
Incorrect COT sizes cause GSP FMC authentication input validation to reject valid firmware or accept mismatched blobs. Missing callbacks break preinit or FMC boot.

## Test/Build Signals
Build signal is successful compilation of FSP variants against the function table. Runtime signal is correct secure-boot wait and GSP FMC handoff behavior.
