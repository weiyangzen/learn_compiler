# Research: sources/linux/drivers/md/dm-switch.c

## Purpose
`dm-switch.c` implements the `switch` target, which maps fixed-size logical regions to one of many underlying paths using a compact packed region table. Userspace can dynamically update region-to-path mappings with a message, making the target useful when there are many regions but no simple stripe-like pattern.

## Important APIs/Data Structures
- `struct switch_path` stores an underlying `dm_dev` and start sector.
- `struct switch_ctx` stores target pointer, number of paths, region size and shift, number of regions, packed region table entry sizing, the `region_table` array, and the flexible path list.
- `region_table_slot_t` is an unsigned long that packs multiple path numbers.
- `switch_get_position()`, `switch_region_table_read()`, and `switch_region_table_write()` manage packed table access.
- `process_set_region_mappings()` parses the bulk userspace update format, including direct `region:path`, implicit `:path`, and repeat `Rcycle,count` forms.

## Control Flow
`switch_ctr()` parses `<num_paths> <region_size> <num_optional_args>` and the path pairs with `dm_read_arg()` helpers, rejects optional arguments because none are currently implemented, allocates context, sets max I/O length to the region size, opens all path devices, allocates a packed region table sized for the target length, initializes mappings round-robin, and sets discard fanout to one.

`switch_map()` computes the logical offset, converts it to a region, reads the path number from the packed table, falls back to path zero if an impossible path number is observed, sets the bio device, and maps the sector to `path.start + offset`. Messages are serialized by a static mutex; only `set_region_mappings` is accepted. Status table output reconstructs constructor arguments but does not dump dynamic region mappings.

Ioctls are passed through to the path selected for sector zero only when the mapped target range exactly matches that path device size. `switch_iterate_devices()` exposes every path as covering the whole logical target length.

## Dependencies
The file depends on the DM target API, argument parsing helpers from `dm-table.c`, vmalloc for potentially large region tables, and module registration via `module_dm(switch)`.

## Integration Points
- Table loading uses `dm_get_device()` and `dm_set_target_max_io_len()`.
- Queue-limit calculation sees every path through `iterate_devices()`.
- Userspace updates mapping through DM target messages.
- DM core calls `prepare_ioctl()` for passthrough ioctl decisions.

## Risks
- Region table updates use plain packed-word writes with `READ_ONCE()` on reads; processors with non-atomic stores can transiently expose invalid path numbers, handled only by fallback to zero.
- The message parser is optimized and strict; malformed hex or bounds errors reject the whole message.
- Status output omits dynamic mappings, so userspace must track updates separately.
- `switch_dtr()` decrements `nr_paths` while releasing devices; destructor assumes context was initialized consistently.
- Large region tables can consume vmalloc space and are rejected only by size checks during construction.

## Test/Build Signals
- Table load tests should cover invalid path counts, region sizes, optional arg count, path pairs, and huge region tables.
- Mapping tests should verify initial round-robin region placement and changed mappings after `set_region_mappings`.
- Message parser tests should cover explicit, implicit, repeat, out-of-range region, and out-of-range path encodings.
- Ioctl passthrough should occur only when sector-zero path covers exactly the target length.
