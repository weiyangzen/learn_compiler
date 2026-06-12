# Research: sources/linux/fs/hfsplus/tables.c

## Purpose
Provides static Unicode lookup tables used by HFS+ filename comparison, hashing, composition, and decomposition. The tables encode Apple Technote #1150 case folding and HFS+ Unicode normalization behavior.

## Important APIs/Data Structures
Defines three exported arrays declared in `hfsplus_fs.h`: `hfsplus_case_fold_table[]`, `hfsplus_decompose_table[]`, and `hfsplus_compose_table[]`. The case-fold table is a high-byte index plus 256-entry subtables, with zero entries also representing ignorable characters in some contexts. The decompose table is a multilevel lookup for mapping precomposed characters to decomposed sequences. The compose table is a nested pair table used to recombine decomposed sequences and includes a Hangul marker entry.

## Control Flow
There is no executable control flow in this file. Runtime consumers perform table-driven traversal: `unicode.c` indexes the case-fold table by high byte and low byte, walks decomposition offsets by Unicode nibbles, and performs binary searches over composition subtables.

## Dependencies
Depends only on `hfsplus_fs.h` for type declarations and external declarations. The data format is tightly coupled to `case_fold()`, `hfsplus_decompose_nonhangul()`, and `hfsplus_compose_lookup()` in `unicode.c`.

## Integration Points
`unicode.c` consumes all three arrays for `hfsplus_strcasecmp()`, `hfsplus_uni2asc_str()`, `hfsplus_asc2uni()`, `hfsplus_hash_dentry()`, and `hfsplus_compare_dentry()`. `unicode_test.c` indirectly verifies selected table behavior through the exported Unicode functions.

## Risks
The arrays are dense, hand-maintained format data; a single offset or sentinel mistake can break lookup for broad character ranges. The table layout is not self-describing, so consumers and data must evolve together. HFS+ uses Unicode 3.2-era normalization semantics, so replacing these with modern generic Unicode tables could change on-disk name ordering and lookup compatibility.

## Test/Build Signals
Build signals include successful linkage of the three arrays into `unicode.c`. Runtime and KUnit signals include case-insensitive equality, composed/decomposed filename equivalence when decomposition is enabled, Hangul normalization behavior, and stable dentry hashes for names that should compare equal.
