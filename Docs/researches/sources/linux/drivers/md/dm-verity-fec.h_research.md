# Research: sources/linux/drivers/md/dm-verity-fec.h

## Purpose
`dm-verity-fec.h` defines the optional forward error correction interface and data structures for dm-verity. It also provides no-op stubs when FEC support is disabled.

## Important APIs/Data Structures
- Reed-Solomon constants define RS(255, k), minimum and maximum parity roots, and deinterleaving buffer geometry.
- Option name macros define `use_fec_from_device`, `fec_blocks`, `fec_start`, and `fec_roots` table parameters.
- `struct dm_verity_fec` stores the parity device, data/parity bufio clients, block and region geometry, RS roots/k value, mempools, buffer cache, and corrected counter.
- `struct dm_verity_fec_io` stores per-bio RS state, erasure positions, corrected output buffer, recursion level, allocated buffer count, and flexible deinterleaving buffers.
- Enabled APIs include `verity_fec_is_enabled()`, `verity_fec_decode()`, status, finish/init I/O, option parsing, destructor, and constructor helpers.
- Disabled builds define `DM_VERITY_OPTS_FEC` as zero and provide inline stubs.

## Control Flow
The main dm-verity constructor allocates `struct dm_verity_fec`, parses optional parameters through this interface, then finalizes setup if a FEC device was provided. Per-I/O setup initializes `io->fec_io` to NULL; decode allocates it only when needed; finish releases it. When FEC is not configured or compiled out, calls collapse to false, no-op, or `-EOPNOTSUPP`/`-EINVAL` stubs.

## Dependencies
The header includes `dm-verity.h` and Linux `rslib.h`. It depends on `CONFIG_DM_VERITY_FEC` to decide whether full declarations or stubs are visible.

## Integration Points
`dm-verity-target.c` includes this header to parse table options, allocate FEC state, recover failed blocks, free per-I/O state, and report status. The structures are private to dm-verity but are referenced from `struct dm_verity` and `struct dm_verity_io`.

## Risks
The flexible array in `struct dm_verity_fec_io` requires allocations sized with `fec_max_nbufs()`. Stubs must preserve call-site semantics when FEC is disabled; mismatched option counts would break table parsing. FEC options are security-sensitive because they define which device blocks are used for correction.

## Test/Build Signals
Compile both with and without `CONFIG_DM_VERITY_FEC`. Runtime tests should include table parsing for every FEC option, absent FEC configuration, invalid roots/block counts, and successful per-I/O allocation/free around corrected and uncorrected verification failures.
