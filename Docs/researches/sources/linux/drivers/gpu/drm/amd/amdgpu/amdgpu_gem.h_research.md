# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gem.h

## Purpose
This header declares AMDGPU GEM object helpers and IOCTL entry points. It defines the interface between DRM driver registration, GEM implementation, VM code, and buffer-object users.

## Important APIs and Data Structures
Important declarations include `amdgpu_gem_object_funcs`, `amdgpu_gem_timeout()`, `amdgpu_gem_force_release()`, `amdgpu_gem_object_create()`, dumb-buffer helpers, GEM create/userptr/mmap/wait/VA/op/list/metadata IOCTL handlers, and `gem_to_amdgpu_bo()`. `AMDGPU_GEM_CREATE_SETTABLE_MASK` defines which creation flags userspace may set.

## Control Flow
The header has no executable flow. Driver registration uses these prototypes in IOCTL and dumb-buffer tables. Other AMDGPU modules call object creation or timeout helpers and convert GEM objects to AMDGPU BOs through the macro.

## Dependencies
It depends on AMDGPU UAPI definitions from `<drm/amdgpu_drm.h>` and DRM GEM declarations. It assumes `struct amdgpu_bo` and `struct amdgpu_device` are visible from including AMDGPU headers.

## Integration Points
`amdgpu_drv.c` consumes the IOCTL declarations for `amdgpu_ioctls_kms`. GEM implementation exports `amdgpu_gem_object_funcs` for BO-backed GEM behavior. The settable-mask macro is part of UAPI validation and must track valid `AMDGPU_GEM_CREATE_*` flags.

## Risks
Adding or removing flags in `AMDGPU_GEM_CREATE_SETTABLE_MASK` changes userspace-visible validation. `gem_to_amdgpu_bo()` assumes every passed GEM object is embedded in `struct amdgpu_bo`; misuse on foreign GEM objects would corrupt memory. Prototype changes require synchronized DRM IOCTL table updates.

## Test and Build Signals
Compilation of AMDGPU driver registration and GEM implementation validates the header. Runtime signals are successful dispatch of all GEM IOCTLs, correct rejection of unknown create flags, and stable BO behavior through GEM handles, mmap, and VM mappings.
