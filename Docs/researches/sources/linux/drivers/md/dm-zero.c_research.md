# Research: sources/linux/drivers/md/dm-zero.c

## Purpose
`dm-zero.c` implements the simple device-mapper `zero` target. It returns zero-filled data for reads, silently drops writes and discards, and rejects unsupported operations.

## Important APIs/Data Structures
- `zero_ctr()` validates that the target takes no arguments and advertises discard support.
- `zero_map()` handles bios: read bios are zero-filled, writes and discards are completed without storage I/O, readahead reads and unknown operations are killed.
- `zero_io_hints()` advertises broad discard limits and 512-byte granularity.
- `zero_target` registers target name `zero`, version `{1, 2, 0}`, `DM_TARGET_NOWAIT`, and constructor/map/io_hints callbacks.

## Control Flow
Device-mapper calls `zero_ctr()` during table load; any argument causes `-EINVAL`. For each bio, `zero_map()` switches on `bio_op()`. Reads call `zero_fill_bio()` and complete immediately unless marked readahead, writes/discards complete immediately, and unsupported operations return `DM_MAPIO_KILL`. Accepted bios return `DM_MAPIO_SUBMITTED` because the target has already ended them.

## Dependencies
The file depends on Linux device-mapper, module/init, and bio APIs. It has no private target state and no backing device dependency.

## Integration Points
The target is registered with `module_dm(zero)` and built when `CONFIG_DM_ZERO` is enabled. It can be used by dmsetup tables as a synthetic zero source/sink and participates in queue-limit negotiation via `io_hints`.

## Risks
All writes are intentionally discarded, so accidental use as persistent storage loses data. Readahead reads are killed to avoid cache pollution, which may surprise callers expecting successful zero readahead. Unsupported operations are killed rather than forwarded because there is no backing device.

## Test/Build Signals
Build signal is `obj-$(CONFIG_DM_ZERO) += dm-zero.o`. Runtime tests should load a zero target with no arguments, reject extra arguments, verify normal reads return zeroes, writes/discards complete successfully without persistence, readahead is killed, and queue limits advertise discard support.
