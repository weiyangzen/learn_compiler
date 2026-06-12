# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fb.h

## Purpose
`intel_fb.h` declares the public Intel framebuffer helper API and plane capability flags used by display plane and framebuffer code.

## Important APIs/data structures
Capability flags describe CCS render/media/color-clear support, X/Y/Yf/4 tiling, and 64K physical placement requirements. The API covers modifier classification, format override lookup, modifier list creation, CCS aux-plane mapping, tile geometry, height alignment, subsampling, aligned offset adjustment, DPT usage checks, fence/remap decisions, GTT view fill, VT-d guard calculation, framebuffer initialization/allocation/creation, and buffer-object retrieval.

## Control flow
Callers use modifier helpers during plane setup and validation, fill framebuffer info during framebuffer creation, compute GTT views during plane state calculation, and retrieve buffer objects or layout properties during pinning and scanout.

## Dependencies
The header includes Linux bits/types and forward-declares DRM and Intel display/framebuffer/plane structures. Implementation details live in `intel_fb.c`.

## Integration points
This header is used by plane code, framebuffer create paths, DPT code, pinning code, and frontbuffer/dirty handling. It forms the contract between user framebuffer metadata and hardware scanout programming.

## Risks
The broad API surface means changes to modifier semantics or layout rules can ripple into plane validation and pinning. Many helpers assume the framebuffer has already passed `intel_framebuffer_init()` validation.

## Test/build signals
Build coverage catches callers using changed prototypes. Runtime confidence comes from framebuffer creation tests, modifier enumeration tests, plane rotation/remap tests, and DPT/CCS scanout validation.
