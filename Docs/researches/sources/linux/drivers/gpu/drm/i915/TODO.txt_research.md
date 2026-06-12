# Research: sources/linux/drivers/gpu/drm/i915/TODO.txt

## Purpose
- Records high-level i915 GEM/GT technical debt and refactoring goals.
- Captures maintainer intent around memory management, scheduling, fence annotations, relocations, helper placement, and moving generic infrastructure out of i915.

## Important APIs/Data Structures
- Mentions discrete memory manager migration toward TTM and landing PCI IDs after enough DG1 support.
- Calls out `drm/scheduler`, `dma_fence` critical section annotations, relocation/VM_BIND direction, `i915_sw_fence`, `i915_utils.h`, `dma_fence_work`, `i915_mm.c`, and tasklet helpers.
- This is a documentation artifact, not an API provider.

## Control Flow
- No build-time or runtime control flow exists. The file influences development priorities and code review context.

## Dependencies
- Depends conceptually on DRM scheduler, DMA fence, TTM, DMA-BUF, VM_BIND-style UAPI, and i915 GEM/GT internals.
- References an external mailing-list discussion for memory helper concerns.

## Integration Points
- Provides context for future refactors across i915 GEM, GT, memory-management, and synchronization code.
- Helps explain why some helpers may migrate to DRM core, DMA-BUF, or generic kernel headers.

## Risks
- TODO text can become stale as upstream architecture evolves; it is not a source of truth for current behavior.
- Items describe broad architectural changes that can affect UAPI, scheduler semantics, and cross-driver helper ownership.

## Test/Build Signals
- No direct test/build signal exists.
- Indirect signals are future patches reducing i915-specific infrastructure, adding VM_BIND-like paths, or moving helpers into shared subsystems without regressions.
