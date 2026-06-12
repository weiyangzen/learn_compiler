# Research: sources/linux/drivers/gpu/drm/xe/xe_lrc_types.h

## Purpose
`xe_lrc_types.h` defines the concrete Logical Ring Context object shared across the Xe submission and debug code.

## Important APIs/Data Structures
`struct xe_lrc` contains the LRC/context/ring BO, system-memory seqno BO, context size and replay size, owning GT, flags for indirect context and indirect ring state, refcount, ring size/tail/old_tail, hardware descriptor, hardware fence context, and cached context timestamp.

The header forward-declares `struct xe_bo` and `struct xe_lrc_snapshot`, and includes `xe_hw_fence_types.h` for `struct xe_hw_fence_ctx`.

## Control Flow
`xe_lrc.c` initializes this structure in `xe_lrc_init()`, sets flags based on platform and WA needs, updates ring fields during command writes, and completes the embedded fence context during destruction. Other modules generally treat the structure as opaque except for inline refcounting through `xe_lrc.h`.

## Dependencies
The header includes Linux `kref` and Xe hardware fence types. It depends on BO and GT definitions being available to implementation files that dereference pointers.

## Integration Points
Exec queues hold references to `struct xe_lrc`, fence code uses `fence_ctx`, BO and VM code use the BO pointers, and utilization code reads `ctx_timestamp`.

## Risks
The ring substructure has both software tail and old-tail state, while hardware tail is stored in the context image. Callers must use helper APIs rather than directly modifying the structure. Flag bits determine BO layout offsets and must remain synchronized with `xe_lrc.c`.

## Test/Build Signals
Compile-time consumers should include this through `xe_lrc.h`. Runtime validation is indirect through LRC creation, submission, fence completion, and teardown without BO leaks or stale references.
