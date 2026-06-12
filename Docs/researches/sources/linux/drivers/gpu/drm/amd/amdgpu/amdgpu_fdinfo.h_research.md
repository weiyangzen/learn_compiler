# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.h

## Purpose
This header declares the AMDGPU fdinfo printer used by the DRM driver. It keeps the procfs reporting entry point separate from the PCI/KMS driver registration file.

## Important APIs and Data Structures
The only API is `amdgpu_show_fdinfo(struct drm_printer *p, struct drm_file *file)`. The function consumes a DRM printer and file, with AMDGPU-private state reached through `file->driver_priv`.

## Control Flow
There is no runtime flow in the header. When CONFIG_PROC_FS support is present, `amdgpu_drv.c` assigns the declared function to `drm_driver.show_fdinfo`, and DRM core invokes it when procfs fdinfo is read.

## Dependencies
The declaration depends on DRM printer and DRM file types from the including context. It avoids pulling in AMDGPU VM or context-manager internals directly.

## Integration Points
The header integrates `amdgpu_fdinfo.c` with the `amdgpu_kms_driver` definition. It is part of the monitoring ABI path for per-process GPU memory and engine usage.

## Risks
Prototype changes must be synchronized with DRM driver's callback type. Broader includes here could create compile dependencies in driver registration code.

## Test and Build Signals
Successful compilation with CONFIG_PROC_FS validates the callback declaration. Runtime confirmation is that `/proc` fdinfo for AMDGPU DRM files contains AMDGPU memory and engine accounting lines.
