# Research: sources/linux/fs/ntfs/upcase.c

## Purpose
This file generates the legacy NTFS driver's default Unicode upcase table. The table is used when a volume's `$UpCase` file is unavailable or matches the default table.

## Important APIs/Data Structures
The only public function is `generate_default_upcase()`. It builds an array of `default_upcase_len` little-endian `__le16` entries. Static tables describe case mappings as ranges with additive deltas, paired duplicate ranges, and explicit word substitutions.

## Control Flow
The function allocates a zeroed table with `kvcalloc`, initializes each entry to identity mapping, applies additive range transformations from `uc_run_table`, applies alternating duplicate mappings from `uc_dup_table`, then installs explicit overrides from `uc_word_table`. The completed table is returned to the caller.

## Dependencies
The file includes `ntfs.h` for allocation flags, endian helpers, `default_upcase_len`, and NTFS types. It does not read the mounted volume; it is a deterministic generator.

## Integration Points
`super.c` calls this function during mount bootstrap to create the global `default_upcase` table under `ntfs_lock`. The resulting table feeds name comparison in `unistr.c` and can be shared by volumes whose on-disk `$UpCase` data matches the default.

## Risks
The generated mapping is a filesystem compatibility contract. Any change in range tables can alter case-insensitive lookup and index collation. Allocation failure returns `NULL`, which forces mount code to rely on the volume-specific table or fail if that also cannot be loaded. The table is little-endian, so callers must not treat entries as native-endian without conversion.

## Test/Build Signals
Useful checks compare generated entries for representative Latin, Greek, Cyrillic, full-width, and explicit override characters. Mount tests should include a volume with valid `$UpCase`, one matching the default table, and one requiring fallback behavior.
