# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_dmem.h

## Purpose
Declares Nouveau device-memory APIs used by SVM/HMM integration, with compile-time stubs when SVM support is unavailable.

## Important APIs/Data Structures
Forward declarations cover DRM, Nouveau DRM/SVMM, and HMM range types. Enabled APIs include `nouveau_dmem_init`, `nouveau_dmem_fini`, `nouveau_dmem_suspend`, `nouveau_dmem_resume`, `nouveau_dmem_migrate_vma`, and `nouveau_dmem_page_addr`.

## Control Flow
When `CONFIG_DRM_NOUVEAU_SVM` is enabled, driver init/PM/SVM paths call the real implementations. Otherwise lifecycle calls compile to no-ops and migration APIs are not declared for use.

## Dependencies
Includes `nvif/os.h` and relies on Linux VM types being visible to callers for `vm_area_struct` and `struct page` use.

## Integration Points
Included by `nouveau_drm.c` for lifecycle hooks and by SVM code that can request migration to device memory. Implemented by `nouveau_dmem.c`.

## Risks
Conditional compilation means call sites must not require migration helpers when SVM is disabled. The no-op lifecycle stubs hide absence of device memory, so feature detection must happen in higher-level SVM paths.

## Test/Build Signals
Build with `CONFIG_DRM_NOUVEAU_SVM=y/m` and disabled. Runtime enabled builds should expose successful dmem init only on Pascal+ with a supported copy engine.
