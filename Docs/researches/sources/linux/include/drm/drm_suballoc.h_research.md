# Research: sources/linux/include/drm/drm_suballoc.h

## Purpose
`drm_suballoc.h` declares a fenced suballocation manager for allocating ranges out of a larger address or memory space while deferring reuse until associated DMA fences signal.

## Important APIs/Data Structures
`DRM_SUBALLOC_MAX_QUEUES` defines the number of fence hash queues. `struct drm_suballoc_manager` stores a waitqueue, hole pointer, ordered allocation list, fenced free queues, total size, and default alignment. `struct drm_suballoc` stores list links, manager pointer, start/end offsets, and an optional fence. APIs initialize/finalize managers, allocate and insert suballoc nodes, allocate a new range, free with fence, read start/end/size, and optionally dump debug info.

## Control Flow
Drivers initialize a manager over a range, request suballocations with size/alignment and interruptibility controls, use offsets while valid, and call `drm_suballoc_free()` with a fence if reuse must wait. The manager queues fenced ranges and wakes sleepers when space becomes available.

## Dependencies
The header depends on DRM memory manager definitions, DMA fences, Linux list/waitqueue types, and optional debugfs printer support.

## Integration Points
It can back GPU ring buffers, command buffers, or other driver-visible ranges where allocations are short-lived and protected by hardware completion fences.

## Risks
Fence lifetime and queue hashing are central risks: freeing too early can overlap active hardware use, while missing fence signaling can stall allocations. Alignment mismatches can waste space or violate hardware requirements. Debug dump is compiled out without debugfs.

## Test/Build Signals
Tests should cover insert/new/free, fenced reuse after signal, blocking and interruptible allocation, alignment, fragmentation, manager finalization with outstanding allocations, and debug dump compilation with and without `CONFIG_DEBUG_FS`.
