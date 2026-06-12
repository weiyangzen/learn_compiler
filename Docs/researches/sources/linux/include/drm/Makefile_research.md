# Research: sources/linux/include/drm/Makefile

## Purpose
This Makefile lists exported DRM UAPI and generated header subdirectories for installation into userspace-visible include trees.

## Important APIs and Data Structures
`header-y` entries name DRM UAPI headers such as `drm.h`, `drm_fourcc.h`, vendor-specific UAPI headers, and scheduler or accelerator interfaces. `subdir-y` entries expose nested vendor/subsystem directories.

## Control Flow
During headers installation, kbuild reads this file and copies listed headers and subdirectories into the generated UAPI include output. It does not compile code directly.

## Dependencies
The file depends on kbuild header-install semantics and the existence of the listed DRM headers and subdirectories.

## Integration Points
Userspace DRM libraries, Mesa, test tools, and kernel UAPI packaging rely on this file to receive the correct exported headers.

## Risks
Omitting a header breaks userspace builds that depend on installed UAPI. Adding an internal-only header would expose unsupported interfaces. Directory entries must match actual tree layout.

## Test and Build Signals
Signals include `make headers_install`, distro header packaging, userspace builds against installed DRM headers, and no missing-file warnings from kbuild.
