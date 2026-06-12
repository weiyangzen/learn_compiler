# Research: sources/linux/net/ceph/striper.c

## Purpose

`striper.c` maps between logical file byte ranges and Ceph object extents according to `struct ceph_file_layout`. It handles stripe units, stripe count, object size, object extent merging, reverse mapping, and object count calculation.

## Important APIs and Data Structures

- `struct ceph_file_layout` provides `stripe_unit`, `stripe_count`, `object_size`, and related pool/namespace fields used by callers.
- `ceph_calc_file_object_mapping()` maps one file offset/length to an object number, object offset, and extent length capped at the current stripe unit.
- `struct ceph_object_extent` records object number, object offset/length, and list linkage.
- `ceph_file_to_extents()` maps a file range into a sorted list of object extents, allocating new extents through a caller-provided allocator and invoking an optional per-stripe action callback.
- `ceph_iterate_extents()` replays mapping over an existing object extent list without allocation.
- `struct ceph_file_extent` records reverse-mapped file offsets and lengths.
- `ceph_extent_to_file()` maps an object range back to one or more file extents.
- `ceph_get_num_objects()` computes the number of objects needed to represent a file size under the layout.

## Control Flow

`ceph_calc_file_object_mapping()` divides the file offset by stripe unit to get a global block number and block offset, divides by stripe count to get stripe number and position, divides by stripes-per-object to get object set and object position, then returns the object number, object offset, and the remaining bytes in the current stripe unit.

`ceph_file_to_extents()` loops until the file range is consumed. For each stripe-sized piece, it maps to an object extent, finds the last extent for that object in the sorted list, merges adjacent extents when possible, or allocates and inserts a new extent at the sorted position. It calls `action_fn` for every mapped piece, including merged pieces, then validates that the resulting list remains sorted and non-overlapping by object number and object offset.

`ceph_iterate_extents()` performs the same file-to-object walk but requires each mapped piece to be contained in the preexisting list; missing coverage returns `-EINVAL`. `ceph_extent_to_file()` calculates how many stripe-unit fragments an object extent spans, allocates an array, and converts each object fragment back to a file offset/length. `ceph_get_num_objects()` rounds file size by full layout periods and adjusts for partially used object sets.

## Dependencies

The file depends on Ceph striper/type headers, kernel list APIs, integer division helpers (`div_u64_rem`, `div64_u64_rem`, `DIV_ROUND_*`), allocation helpers, min/max macros, and Ceph debug/WARN macros.

## Integration Points

`osd_client.c` uses `ceph_calc_file_object_mapping()` when building object requests for file extents. Higher-level Ceph filesystem and block code can use `ceph_file_to_extents()` to group file IO into object operations and `ceph_extent_to_file()` for reverse mapping object results back to file ranges.

## Risks

The layout must be valid: zero `stripe_unit`, zero `stripe_count`, or object sizes not aligned to stripe units would break division and mapping assumptions. `ceph_file_to_extents()` assumes successive calls sharing a list map sorted file extents; violating that can trip the sorted-list validation or produce inefficient fragmentation. Reverse mapping allocates based on object span across stripe units and callers must free the returned array. The action callback runs for merged extents too, so callbacks must tolerate cumulative `oe_len` changes.

## Test and Build Signals

Build requires Ceph striper definitions and 64-bit division helpers. Useful tests include single-stripe mapping, ranges crossing stripe-unit boundaries, multiple stripe positions, object extent merge behavior, sorted-list violation detection, iterate over populated extents, reverse mapping object extents spanning multiple stripe units, zero-length reverse mapping, and object count at exact and partial layout periods.
