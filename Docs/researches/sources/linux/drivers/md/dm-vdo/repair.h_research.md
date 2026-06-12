# Research: sources/linux/drivers/md/dm-vdo/repair.h

## Purpose

`repair.h` declares the public repair/recovery entry points for dm-vdo. It is the narrow interface through which the target/load path starts dirty-volume repair and through which the slab-depot recovery path replays recovery-journal entries into per-allocator slab journals.

## Important APIs/Data Structures

The header includes `types.h` for opaque dm-vdo type declarations used by the prototypes.

It declares:

- `void vdo_replay_into_slab_journals(struct block_allocator *allocator, void *context);` This is the slab-depot callback implemented in `repair.c`. The `context` is expected to be a `struct repair_completion *` supplied by the repair pipeline while loading the slab depot.
- `void vdo_repair(struct vdo_completion *parent);` This is the repair entry point implemented in `repair.c`. It uses the parent completion's VDO pointer and notifies the parent when recovery, rebuild, or failure completes.

No structs are defined in this header. The repair state remains private to `repair.c`.

## Control Flow

External control flow enters through `vdo_repair()`, normally from the dm-vdo load path after detecting a dirty volume, forced rebuild, or upgrade rebuild. `vdo_repair()` asynchronously reads and parses the recovery journal, replays block-map state, loads the slab depot, invokes slab-journal replay callbacks, drains metadata, and then completes the supplied parent completion.

During slab depot loading, the depot calls `vdo_replay_into_slab_journals()` for each block allocator. That function replays only the journal entries that belong to slabs owned by the allocator's physical zone and reports completion through the allocator completion.

## Dependencies

The header depends on `types.h` for declarations of `struct block_allocator` and `struct vdo_completion`. Its implementation depends on `repair.c`, while callers depend on slab depot and target lifecycle code to supply the correct allocator and completion contexts.

## Integration Points

`dm-vdo-target.c` includes this header to call `vdo_repair()` during recovery/rebuild load states. `slab-depot.c` includes it so depot loading can call `vdo_replay_into_slab_journals()` for allocator-local slab journal recovery. `recovery-journal.c` is not exposed through this header, but `repair.c` coordinates closely with it by parsing the journal format and reinitializing the journal after repair.

## Risks

The `void *context` argument for `vdo_replay_into_slab_journals()` is intentionally opaque at the header boundary but must be a valid repair context from `repair.c`. Misuse by another caller would not be type-checked.

Both functions are asynchronous and thread-sensitive in the implementation. Callers must invoke `vdo_repair()` from the admin thread and `vdo_replay_into_slab_journals()` in the physical-zone allocator recovery context expected by `repair.c`.

Because the header exposes only prototypes, signature changes require coordinated updates in target and slab-depot call sites but do not expose repair internals.

## Test/Build Signals

Build coverage should catch mismatched prototypes between `repair.h`, `repair.c`, `dm-vdo-target.c`, and `slab-depot.c`. Runtime coverage should ensure dirty-load paths call `vdo_repair()` with a valid parent completion and that slab depot recovery invokes `vdo_replay_into_slab_journals()` with the repair context created by `vdo_repair()`.
