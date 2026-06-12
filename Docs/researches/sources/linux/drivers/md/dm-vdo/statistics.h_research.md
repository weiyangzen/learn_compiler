# Research: sources/linux/drivers/md/dm-vdo/statistics.h

## Purpose
`statistics.h` defines the reporting schema for VDO runtime statistics. It groups counters for allocator activity, journal commits, compression packing, slab journals, slab summaries, reference counts, block-map cache behavior, dedupe locks, errors, BIO traffic, memory use, UDS index activity, and top-level VDO device state.

## Important APIs/Data Structures
The header defines `STATISTICS_VERSION = 36` and a family of plain data structures: `block_allocator_statistics`, `commit_statistics`, `recovery_journal_statistics`, `packer_statistics`, `slab_journal_statistics`, `slab_summary_statistics`, `ref_counts_statistics`, `block_map_statistics`, `hash_lock_statistics`, `error_statistics`, `bio_stats`, `memory_usage`, `index_statistics`, and the aggregate `vdo_statistics`.

`struct vdo_statistics` is the integration object. It includes capacity and usage fields, mode/recovery state, nested subsystem statistics, instance/VIO counts, dedupe timeout and flush counters, logical block size, inbound/outbound BIO summaries, and memory/index statistics.

## Control Flow
There is no executable control flow in this header. Subsystems fill their portion of `struct vdo_statistics` and increment their own nested counters during operation. Aggregation functions elsewhere, such as the slab-depot statistics collector, copy or sum per-zone counters into this schema.

## Dependencies
The only local include is `types.h`, needed for block-count typedefs. The header otherwise uses fixed-width integer and boolean types made available through included kernel/VDO headers.

## Integration Points
Statistics producers across VDO write into the nested structures. User-visible reporting code depends on `STATISTICS_VERSION` and the layout of `struct vdo_statistics` to interpret fields consistently. Slab-depot code fills allocator, slab journal, slab summary, reference count, and recovery percentage fields.

## Risks
The schema is versioned and likely externally observed. Adding, reordering, or resizing fields can break consumers unless the version and serialization/reporting logic are updated together. Many counters are read from other threads; producers need appropriate atomics, `READ_ONCE()`, or subsystem-owned aggregation discipline.

## Test/Build Signals
Build coverage should catch missing type definitions, but compatibility requires tests that compare exported stats names/order/version against expected userspace output. Runtime tests should exercise nonzero counters for allocation, journal writes, block-map activity, errors, BIO classification, and dedupe/index paths.
