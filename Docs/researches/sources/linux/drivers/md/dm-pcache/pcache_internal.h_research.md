# Research: sources/linux/drivers/md/dm-pcache/pcache_internal.h

## Purpose
`pcache_internal.h` provides low-level shared constants, logging macros, persistent metadata headers, CRC calculation, sequence-number comparison, and latest-valid-metadata selection for dm-pcache.

## Important APIs/Data Structures
- `PCACHE_META_INDEX_MAX` defines the number of redundant metadata copies, currently two.
- `struct pcache_meta_header` stores CRC, 8-bit sequence, version, and reserved fields.
- `pcache_meta_crc()` computes CRC32C over a metadata block excluding the CRC field.
- `pcache_meta_seq_after()` compares 8-bit sequence values with wraparound semantics.
- `pcache_meta_find_latest()` scans redundant metadata slots, validates CRCs, selects the latest sequence, and copies it into caller storage.

## Control Flow
Metadata writers in other files update their payload, increment the sequence, recompute CRC, rotate the active slot, and flush to persistent memory. On load, `pcache_meta_find_latest()` iterates each slot at `meta_max_size` stride, uses `copy_mc_to_kernel()` to tolerate machine-check-capable persistent-memory reads, skips failed CRCs, picks the newest valid sequence, and copies the chosen metadata back to the caller.

## Dependencies
The header includes Linux delay and CRC32C support. It assumes persistent-memory metadata readers can use `copy_mc_to_kernel()` and that metadata structures embed `struct pcache_meta_header` at offset zero. Logging uses standard `pr_err`, `pr_info`, and `pr_debug`.

## Integration Points
Segment info and cache segment generation metadata both use this helper contract. Any future dm-pcache persistent metadata format can reuse `pcache_meta_header` and `pcache_meta_find_latest()` if it follows the same header-at-front and fixed-slot layout.

## Risks
The sequence number is only 8 bits, so correctness depends on comparing only a small redundant set and not trying to infer long histories. `pcache_meta_crc()` assumes `meta_size >= 4` and that the CRC field occupies the first four bytes. `pcache_meta_find_latest()` returns `NULL` for no valid copy, which callers must distinguish from hardware-copy errors returned as `ERR_PTR(-EIO)`.

## Test/Build Signals
Build coverage comes from all dm-pcache files that include the header. Focused tests should corrupt one metadata copy, corrupt both copies, wrap sequence values, and inject `copy_mc_to_kernel()` failures if the test framework supports persistent-memory fault injection.
