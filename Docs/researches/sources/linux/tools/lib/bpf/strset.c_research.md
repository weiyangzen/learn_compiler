# Research: sources/linux/tools/lib/bpf/strset.c

## Purpose
Implements a compact string set that stores unique NUL-terminated strings in one contiguous data blob and indexes them by offset.

## Important APIs/Data Structures
`struct strset` holds `strs_data`, current length, capacity, maximum length, and a `hashmap` keyed by offsets into the blob. Public functions are `strset__new`, `strset__free`, `strset__data`, `strset__data_size`, `strset__find_str`, and `strset__add_str`.

## Control Flow
Creation allocates the set and hashmap, optionally copies initial string data, and walks NUL-terminated entries to populate the hash index while tolerating duplicate string contents. Lookup and insertion temporarily copy the queried string at the current end of the buffer so the hashmap's offset-based hash/equality functions can compare it. Add commits by inserting into the hashmap and advancing `strs_data_len`; find leaves the temporary bytes uncommitted.

## Dependencies
Depends on libbpf's `hashmap`, `str_hash`, `libbpf_add_mem`, ERR_PTR helpers, libc allocation, and string functions.

## Integration Points
Useful for BTF or ELF string-table construction where callers need stable offsets into a packed string region.

## Risks
Initial data must be valid NUL-separated strings; malformed data can overrun logical entries during `strlen`. `strset__find_str` requires spare capacity because it stages temporary bytes. Offset zero is a valid string offset despite comments saying successful offsets are greater than zero.

## Test/Build Signals
Tests should cover empty and initialized sets, duplicate handling, offset stability after realloc, max-size exhaustion, lookup without commit, and malformed or zero-length string entries if accepted by callers.
