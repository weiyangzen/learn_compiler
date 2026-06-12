# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/base.c

## Purpose
`base.c` implements common FSP subdevice construction, destruction, preinitialization, and public wrappers for GSP FMC boot verification and dispatch.

## Important APIs/Data Structures
`nvkm_fsp_boot_gsp_fmc()` delegates to `fsp->func->cot.boot_gsp_fmc`. `nvkm_fsp_verify_gsp_fmc()` checks supplied hash, key, and signature sizes against the chip function table. `nvkm_fsp_new_()` allocates `struct nvkm_fsp`, stores its function table, constructs the subdevice, and constructs the Falcon at base `0x8f2000`.

## Control Flow
During subdevice preinit, `nvkm_fsp_preinit()` calls the chip `wait_secure_boot` hook. Destruction tears down the Falcon. FMC boot calls are routed through the COT function table after callers can validate blob sizes.

## Dependencies
It depends on the private FSP header, NVKM subdevice lifecycle helpers, object allocation, and Falcon construction/destruction with `gp102_flcn_emem_pio`.

## Integration Points
It links chip-specific FSP implementations into the common NVKM subdevice lifecycle and provides the call surface used by GSP boot code.

## Risks
If `wait_secure_boot` times out, GSP boot cannot proceed. If the function table is incomplete, wrappers dereference missing callbacks. Size validation only checks lengths, not contents.

## Test/Build Signals
Build signal is successful linkage of `nvkm_fsp_new_` and wrappers. Runtime signal is preinit returning zero after secure boot and successful FMC boot command dispatch.
