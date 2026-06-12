# Research: sources/linux/drivers/gpu/drm/xe/xe_pt_walk.h

## Purpose
`xe_pt_walk.h` defines the generic data structures, callbacks, helpers, and entry points for walking Xe GPU page-table trees.

## Important APIs/Data Structures
- `struct xe_ptw` is the base class for page-table nodes with child and staging arrays.
- `struct xe_pt_walk` holds callback ops, level shifts, maximum level, shared-walk mode, and staging selection.
- `xe_pt_entry_fn` is the callback signature for entry and post-descend hooks.
- `struct xe_pt_walk_ops` groups `pt_entry` and optional `pt_post_descend`.
- `xe_pt_walk_range()` and `xe_pt_walk_shared()` are implemented in `xe_pt_walk.c`.
- Inline helpers `xe_pt_covers()`, `xe_pt_num_entries()`, and `xe_pt_offset()` calculate range coverage and offsets.

## Control Flow
The inline helpers perform deterministic arithmetic from virtual-address ranges and per-level shift tables. The declared walk functions drive callback-based traversal.

## Dependencies
It includes Linux `pagewalk.h` for `enum page_walk_action` and Linux integer/page types.

## Integration Points
- `struct xe_pt` embeds `struct xe_ptw` via `xe_pt_types.h`.
- `xe_pt.c` supplies bind, unbind, and zap callback implementations.
- Staging selection lets walkers operate on uncommitted page-table topology during prepare/abort phases.

## Risks
- The shift table must match the page-table format currently being walked; compact 64K L0 handling changes shifts dynamically.
- `xe_pt_offset()` masks addresses differently for non-root levels, so wrong `max_level` or shift data corrupts traversal.
- Shared walk mode changes traversal semantics and should only be used by callbacks designed for shared page tables.

## Test/Build Signals
- Compile coverage validates callback users.
- VM bind/unbind, huge-page, 64K compact, and shared-table zap tests exercise the arithmetic helpers and traversal modes.
