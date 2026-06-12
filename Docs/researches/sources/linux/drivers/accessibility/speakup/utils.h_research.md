# Research: sources/linux/drivers/accessibility/speakup/utils.h

## Purpose
Unlike the in-kernel Speakup files, this header is a small userspace-oriented utility layer for parsing Speakup key/input data. It provides file-opening, error handling, and a simple hash-table for symbolic key lookup and insertion.

## Important APIs/Data Structures
`struct st_key` stores a name, linked-list pointer, numeric value, and shift classification. Global storage is preallocated in `key_table[MAXKEYS]`, with `extra_keys` used for collision-chain overflow entries. Utility state includes `filename`, `FILE *infile`, `lc` line count, and default name/value pointers. Inline helpers are `open_input()`, `oops()`, `hash_name()`, `find_key()`, and `add_key()`.

## Control Flow
`open_input()` constructs a path and opens the input file, aborting on failure. `hash_name()` lowercases the input string in place while computing a 101-bucket hash. `find_key()` walks the collision chain for an existing entry. `add_key()` inserts a new entry into the hash table, allocating from the static overflow area and refusing duplicates or table overflow through `oops()`, which prints filename/line diagnostics and exits.

## Dependencies
This header uses `stdio` APIs, C library string/character helpers, and process termination through `exit(1)`. It is not kernel-runtime code and assumes a userspace build environment.

## Integration Points
Its main integration point is any Speakup table-generation or parsing utility that needs symbolic key storage. The in-place normalization in `hash_name()` means callers must provide mutable strings, not string literals.

## Risks
The API is intentionally fatal on most errors, which is acceptable for a generator tool but unsuitable for library-style reuse. `hash_name()` mutates input text, which can surprise callers. Storage is fixed-size, so large key sets fail hard instead of growing dynamically.

## Test/Build Signals
Build signals are the reliance on `stdio.h` and libc behavior rather than kernel headers. Runtime validation should cover duplicate-key detection, hash collisions, path construction, lowercase normalization, and exhaustion of `MAXKEYS`.
