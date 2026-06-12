# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ioc32.c

## Purpose
`amdgpu_ioc32.c` implements the 32-bit compatibility ioctl entry point for AMDGPU KMS. It routes legacy/core DRM ioctls through DRM compat handling and AMDGPU driver ioctls through the normal AMDGPU DRM ioctl dispatcher.

## Important APIs/Data Structures
- `amdgpu_kms_compat_ioctl(struct file *filp, unsigned int cmd, unsigned long arg)` is the only function in the file.
- It derives the ioctl number with `DRM_IOCTL_NR(cmd)` and compares it to `DRM_COMMAND_BASE`.

## Control Flow
If the ioctl number is below `DRM_COMMAND_BASE`, the call is a core DRM ioctl and is passed to `drm_compat_ioctl`. Otherwise it is considered a driver command and passed to `amdgpu_drm_ioctl` with the original file, command, and argument.

## Dependencies
The file includes Linux compat support, AMDGPU DRM UAPI, DRM ioctl helpers, and `amdgpu_drv.h`. It depends on DRM's compat ioctl layer and AMDGPU's normal ioctl dispatcher.

## Integration Points
The function is used by the DRM file operations compat path for 32-bit userspace running on a 64-bit kernel. It keeps AMDGPU command handling centralized in `amdgpu_drm_ioctl` while preserving DRM core compat translations.

## Risks
The routing boundary is only `DRM_COMMAND_BASE`; any ioctl with command numbering mistakes would be sent to the wrong dispatcher. Driver-specific ioctl structures must be compatible with `amdgpu_drm_ioctl` handling for 32-bit userspace.

## Test/Build Signals
Build signals include `CONFIG_COMPAT` context and availability of DRM compat helpers. Runtime signals include successful 32-bit userspace DRM core ioctls and AMDGPU command ioctls without structure translation failures.
