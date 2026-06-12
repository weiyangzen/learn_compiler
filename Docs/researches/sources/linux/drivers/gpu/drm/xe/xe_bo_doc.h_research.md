# Research: sources/linux/drivers/gpu/drm/xe/xe_bo_doc.h

## Purpose
`xe_bo_doc.h` is a kernel-doc narrative for Xe buffer objects. It explains how TTM manages BO creation, placement, validation, eviction, movement, suspend/resume save/restore, and rebind behavior.

## Important APIs/Data Structures
This file declares no callable APIs. Its important concepts are kernel BOs, user BOs, private BOs tied to a VM, external BOs with independent reservations and possible PRIME sharing, placement masks, validation, runtime eviction, pinned BO restore, and VMA rebind after movement.

## Control Flow
The documented lifecycle is: create a BO with placement constraints, let TTM validate and allocate/move backing store, route evictions through Xe move callbacks, mark affected VMAs for rebind, and restore VRAM-backed pinned objects around suspend/resume using CPU or GPU copies depending on object type.

## Dependencies
The documentation assumes TTM placement/eviction, DRM GEM/PRIME sharing, Xe VM_BIND, GGTT mappings, GT migration engines, VM locking, and suspend/resume power loss behavior for VRAM.

## Integration Points
It describes behavior implemented primarily in `xe_bo.c`, `xe_bo.h`, `xe_bo_types.h`, and `xe_bo_evict.c`. It also provides conceptual context for VM rebind workers, page fault handling, GGTT restore, and migration engine use.

## Risks
Documentation can drift from implementation. Areas called out as future work, such as reducing pinned kernel BO restore needs or making some kernel BOs evictable, signal active design pressure. The text also relies on TODO links that may not yet exist.

## Test/Build Signals
Kernel-doc builds can validate formatting. Behavioral accuracy is indirectly tested by BO creation, VM bind, eviction, suspend/resume, and migration tests rather than by this header itself.
