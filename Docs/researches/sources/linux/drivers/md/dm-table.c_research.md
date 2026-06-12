# Research: sources/linux/drivers/md/dm-table.c

## Purpose
`dm-table.c` owns device-mapper table construction, target loading, device reference tracking, target lookup indexing, queue type detection, mempool allocation, queue-limit aggregation, inline crypto profile stacking, event callbacks, suspend/resume target callbacks, and helper APIs used by target constructors.

## Important APIs/Data Structures
- `struct dm_table` fields are manipulated here: target arrays, high-sector array, btree index levels, device list, queue type, mempools, crypto profile, mode, event callback, mapped-device pointer, and target-type constraints.
- Btree constants `KEYS_PER_NODE` and `CHILDREN_PER_NODE` shape the sector-to-target lookup index.
- Device tracking uses `struct dm_dev_internal` entries on `t->devices` with refcounts and open modes.
- Constructor helper APIs include `dm_get_device()`, `dm_put_device()`, `dm_split_args()`, `dm_read_arg()`, `dm_read_arg_group()`, `dm_shift_arg()`, and `dm_consume_args()`.
- Table lifecycle APIs include `dm_table_create()`, `dm_table_add_target()`, `dm_table_complete()`, `dm_table_destroy()`, `dm_calculate_queue_limits()`, and `dm_table_set_restrictions()`.

## Control Flow
Table creation allocates a rounded target/highs array and initializes table defaults. `dm_table_add_target()` validates contiguity, target length, singleton/immutable/read-only constraints, looks up the target type with module autoload support, splits parameters, calls the target constructor, records the target high sector, and updates table flags such as flush bypass behavior.

`dm_table_complete()` determines queue mode, builds the btree index, constructs an inline crypto profile, and allocates mapped-device mempools. Queue mode selection rejects mixed bio/request targets, handles hybrid targets based on the live table, upgrades bio-based tables to DAX when supported, and requires request-based tables to have exactly one immutable, non-splitting, request-stackable target.

Device handling resolves paths or major:minor values, prevents a table from directly using its own mapped disk, reuses existing opens with refcounts, upgrades open mode safely, and releases table devices when references drop. Target argument parsing destructively tokenizes parameter strings with backslash escaping.

Queue-limit calculation initializes stacking limits, walks all targets and devices, stacks lower queue limits, validates device ranges, zoned alignment, logical block alignment, integrity support, and target I/O hints. `dm_table_set_restrictions()` disables unsupported features such as nowait, poll, discard, write-zeroes, secure erase, DAX, zoned resources, and atomic writes, updates queue limits, revalidates zones, and transfers crypto profiles to the queue.

Lookup uses a compact btree of high-sector keys built from target boundaries; `dm_table_find_target()` descends the index to return the target covering a sector. Suspend/resume helpers call target presuspend, undo, postsuspend, preresume, and resume callbacks under the mapped-device suspend lock.

## Dependencies
The file depends on `dm-core.h`, `dm-rq.h`, block queue limits, blk-mq, blk-integrity, device lookup, mount/namei helpers, DAX, zoned-device support, and optional blk inline encryption APIs. It also relies on the target registry from `dm-target.c` and target callback contracts.

## Integration Points
- DM ioctl/table loading code builds tables through this API.
- Target modules call exported helpers to parse args and open/release devices.
- DM core uses completed tables for I/O lookup, queue setup, suspend/resume, event notification, and async request-queue running.
- Request-based setup uses `dm_get_reserved_rq_based_ios()` and `dm_rq_clone_bio_info` from `dm-rq.h`.
- Queue-limit and crypto stacking integrate all target `iterate_devices()` and `io_hints()` callbacks.

## Risks
- Target constructor failures must release target type references without calling target destructors on partially constructed targets.
- Device open-mode upgrades must avoid swapping out a `dm_dev` while concurrent readers use it.
- Queue type detection rejects many invalid combinations; target feature flags must accurately describe target behavior.
- Queue-limit stacking has many edge cases: zoned devices, logical block alignment at target boundaries, DAX, integrity, discards, secure erase, atomic writes, and inline crypto.
- Btree index correctness depends on contiguous, ordered targets and accurate `highs` values.
- `dm_split_args()` mutates the input string; callers must not expect original parameter formatting afterward.

## Test/Build Signals
- Build should cover configurations with and without blk inline encryption, DAX, and zoned block support.
- Table load tests should exercise gaps, zero lengths, too-large devices, unknown targets, singleton/immutable rules, and read-only restrictions.
- Queue-limit tests should include mixed devices, zoned alignment, logical block alignment, discard/write-zeroes/secure erase capability changes, and DAX/crypto propagation.
- Lookup tests should verify `dm_table_find_target()` across target boundaries and beyond table size.
- Suspend/resume tests should confirm target callback ordering and error propagation from `preresume()`.
