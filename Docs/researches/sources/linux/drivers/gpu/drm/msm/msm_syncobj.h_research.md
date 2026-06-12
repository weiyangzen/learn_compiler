# Research: sources/linux/drivers/gpu/drm/msm/msm_syncobj.h

## Purpose
This header declares MSM syncobj helper structures and functions shared by submit and VM_BIND ioctl implementations.

## Important APIs/Data Structures
The main data structure is `struct msm_syncobj_post_dep`, containing `struct drm_syncobj *syncobj`, a timeline `point`, and an optional `struct dma_fence_chain *chain`. The declared functions are `msm_syncobj_parse_deps()`, `msm_syncobj_reset()`, `msm_syncobj_parse_post_deps()`, and `msm_syncobj_process_post_deps()`.

## Control Flow
The header defines no runtime control flow. It documents the dependency helper contract: parse input dependencies into scheduler jobs, optionally reset input syncobjs, parse output dependencies, and publish a completion fence to them.

## Dependencies
It depends on DRM device, DRM syncobj, and DRM GPU scheduler headers.

## Integration Points
`msm_gem_submit.c` and `msm_gem_vma.c` include this header for explicit sync handling. `msm_syncobj.c` provides the implementations.

## Risks
Callers own cleanup of returned arrays and must free `chain` and put `syncobj` references when appropriate. The header exposes DRM types directly, so it is coupled to DRM syncobj and scheduler APIs.

## Test/Build Signals
Build signals include callers matching the prototypes. Runtime signals are covered by submit and VM_BIND syncobj dependency tests.
