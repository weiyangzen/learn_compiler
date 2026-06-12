# Research: sources/linux/drivers/md/dm-vdo/slab-depot.h

## Purpose
`slab-depot.h` declares the slab depot subsystem: VDO's physical block allocation layer, slab reference-count metadata, slab journals, slab summaries, per-zone block allocators, scrubbers, and external APIs for allocation, recovery, resize, drain/resume, and statistics.

## Important APIs/Data Structures
Key data structures include `struct slab_depot`, `struct block_allocator`, `struct vdo_slab`, `struct slab_journal`, `struct reference_block`, `struct search_cursor`, `struct slab_scrubber`, `struct slab_actor`, `struct slab_iterator`, `struct slab_summary_block`, and `struct atomic_slab_summary_statistics`. The header also defines `enum reference_status`, `enum slab_rebuild_status`, `enum block_allocator_drain_step`, and `enum slab_depot_load_type`.

The public functions cover replay/rebuild (`vdo_attempt_replay_into_slab()`, `vdo_adjust_reference_count_for_rebuild()`), allocation (`vdo_allocate_block()`, `vdo_acquire_provisional_reference()`, `vdo_release_block_reference()`), reference updates (`vdo_modify_reference_count()`), depot lifecycle (`vdo_decode_slab_depot()`, `vdo_free_slab_depot()`, `vdo_record_slab_depot()`), load/prepare (`vdo_load_slab_depot()`, `vdo_prepare_slab_depot_to_allocate()`), resize (`vdo_prepare_to_grow_slab_depot()`, `vdo_use_new_slabs()`, `vdo_abandon_new_slabs()`), admin operations (`vdo_drain_slab_depot()`, `vdo_resume_slab_depot()`), and reporting.

## Control Flow
The comments define the intended execution model: load operations run on the admin thread; ordinary allocation and reference-count updates run on the owning physical-zone thread; recovery-journal requests for slab journal tail commits are scheduled from the journal thread onto physical-zone threads; save operations must use the same admin thread as load. The type layout supports that model by giving each physical zone its own `block_allocator`, dirty slab-journal list, summary state, VIO pools, scrubber, and stats.

## Dependencies
This header depends on kernel atomics, `dm-kcopyd`, lists, and local VDO headers for numeric types, admin state, completions, data VIOs, encodings, physical zones, priority tables, recovery journals, statistics, base types, VIOs, and wait queues. It exposes many local types by pointer, so changes here have broad recompilation impact.

## Integration Points
`slab-depot.h` is included by allocator users, recovery and rebuild code, statistics collectors, and VDO lifecycle code. `struct block_allocator` embeds `struct vdo_completion`, so the completion subsystem can recover allocator state through `vdo_as_block_allocator()`. `struct slab_depot` links to `struct vdo`, action-manager scheduling, persisted slab configuration, slab arrays, summary storage, and per-zone allocators.

## Risks
The header encodes concurrency assumptions rather than enforcing them through locks. Field layout changes can affect code that aggregates stats locklessly with `READ_ONCE()` or atomics. Several values are persisted or derived from on-disk structures, including slab configuration, journal sequence state, and slab summary entries; incompatible changes require encoding/version care. The flexible `allocators[]` member means allocation size must match `zone_count`.

## Test/Build Signals
Build failures in many VDO files are expected if declarations or structure fields change. Tests should exercise admin-thread load/save, physical-zone allocation/reference updates, recovery-journal tail-commit scheduling, and resize with `new_slabs`. Static checks should verify that `struct slab_depot` allocation uses the counted flexible-array size and that callers respect thread-context comments.
