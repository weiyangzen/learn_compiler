# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.h

## Purpose
Declares AGP helper functions when AGP support is built and provides no-op or `-ENOSYS` stubs otherwise.

## Important APIs/Data Structures
Declares `nvkm_agp_ctor`, `nvkm_agp_dtor`, `nvkm_agp_preinit`, `nvkm_agp_init`, and `nvkm_agp_fini`. Includes `priv.h` for `struct nvkm_pci`.

## Control Flow
No runtime control flow beyond inline stubs in non-AGP builds. The preprocessor selects real prototypes or stubs based on `CONFIG_AGP` and module state.

## Dependencies
Depends on kernel AGP configuration macros and private PCI definitions.

## Integration Points
Included by `agp.c` and `base.c` so PCI lifecycle code can call AGP helpers unconditionally.

## Risks
Stub `nvkm_agp_init` returns `-ENOSYS`; callers must avoid invoking it unless an AGP bridge was constructed. Include guard placement is tied to the conditional AGP block.

## Test/Build Signals
Build both AGP-enabled and AGP-disabled configurations. Runtime behavior is indirect through PCI preinit/init/fini AGP branches.
