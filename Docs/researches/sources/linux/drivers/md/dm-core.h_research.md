# Research: sources/linux/drivers/md/dm-core.h

## Purpose

This header defines Device Mapper core-internal structures shared by core implementation files such as `dm.c`, `dm-rq.c`, and `dm-table.c`. It describes mapped-device state, table layout, per-original-bio and per-target-bio bookkeeping, core limits, flags, static keys, and small helper accessors. It is explicitly not a target-facing API for direct member access.

## Important APIs/Data Structures

- `struct mapped_device` is the internal representation of a DM device. It contains suspend and table locks, the live table pointer, queue and queue mode, holder/open counts, disk and dax handles, pending I/O accounting, deferred and requeue work, event queues, blk-mq tag set support, stats, internal suspend count, mempools, kobject completion holder, SRCU I/O barrier, optional zoned state, and optional IMA measurements.
- `struct dm_table` stores one loaded mapping table: owning mapped device, queue mode, btree index arrays, target array, immutable target type, integrity and singleton flags, open mode, device list, event callback, mempools, and optional inline encryption profile.
- `struct dm_md_mempools` groups the bio sets used for mapped-device I/O object allocation.
- `struct dm_target_io` is allocated per cloned target bio and records the owning `dm_io`, target, target bio number, old sector, length pointer, flags, and embedded clone bio.
- `struct dm_io` is allocated per original bio and contains accounting status, original bio, split progress, status aggregation, requeue linkage, mapped-device pointer, and the first embedded target I/O.
- Flag definitions cover mapped-device lifecycle and behavior (`DMF_*`), target-I/O state (`DM_TIO_*`), and original-I/O accounting/split/stat state (`DM_IO_*`).
- Inline helpers include `dm_get_size`, `dm_get_stats`, `dm_emulate_zone_append`, `dm_table_get_target`, target/original I/O flag accessors, kobject completion lookup, and status-buffer overflow detection.

## Control Flow

- Table loading allocates `dm_table`, target arrays, indexes, device lists, and `dm_md_mempools`. Core mapping code later searches the table and uses `dm_table_get_target()` to retrieve the selected target.
- Incoming original bios are wrapped in `struct dm_io`; cloned bios are represented by `struct dm_target_io`. The embedded-bio layout constants allow core code to recover bookkeeping from clone bio pointers.
- Suspend, freeze, deferred remove, queue stop, and zoned append emulation are represented as bits in `mapped_device.flags` and are consumed by core code outside this header.
- Deferred I/O and requeue work fields let DM core hold bios while suspended or rebuild requeued bios from `dm_io` state.
- Events are published through per-device event queues and the global event declaration at the bottom of the file.

## Dependencies

- Kernel headers for kthreads, time, blk-mq, inline encryption profile support, jump labels, and block trace events.
- DM internal headers `dm.h` and `dm-ima.h` for target/table-visible types, stats, and IMA measurement state.
- Conditional dependencies on zoned block support, inline encryption, and IMA through preprocessor guards.
- External definitions in DM core C files for `dm_io_rewind`, `__dm_get_module_param`, `dm_global_event_nr`, `dm_global_eventq`, and `dm_issue_global_event`.

## Integration Points

- DM core implementation files use this header as their shared structural contract; target implementations should use public DM APIs instead of dereferencing `mapped_device` or `dm_table`.
- Target modules indirectly interact with these structures when DM core invokes target hooks, clones bios, accounts I/O, emits table events, stacks queue limits, or suspends a table.
- `dm-cache-target.c` and `dm-clone-target.c` rely on DM core behavior exposed through public functions, while this header explains the internal objects behind those hooks.
- Sysfs/kobject teardown uses `dm_kobject_holder` and `dm_get_completion_from_kobject()` to synchronize release.

## Risks

- Layout-sensitive embedded bio offsets are critical. Changes to `struct dm_target_io` or `struct dm_io` must preserve the assumptions used by clone-bio recovery code.
- The live table pointer is RCU-protected; callers must follow the documented access rules rather than directly dereferencing `mapped_device.map`.
- Flag bit meanings coordinate code spread across several DM core files. Reusing or reordering bits without updating all users can break suspend, removal, queue, or zoned behavior.
- The header warns that targets must not directly access `mapped_device` or `dm_table` members. Violating that boundary would couple targets to unstable core internals.
- Optional fields under config guards require care when writing code that must build across kernel configurations.

## Test/Build Signals

- Build signal: changes here should be validated by compiling DM core and request/bio-based targets because structure layout and helper declarations are consumed across multiple translation units.
- Runtime signal: suspend/resume, table reload, deferred I/O, requeue, stats, events, and blk-mq paths exercise the state fields declared here.
- Debug signal: magic values in `dm_target_io` and `dm_io` help catch corrupted or misidentified embedded I/O objects.
- Configuration signal: builds with and without `CONFIG_BLK_DEV_ZONED`, `CONFIG_IMA`, and `CONFIG_BLK_INLINE_ENCRYPTION` should continue to compile.
