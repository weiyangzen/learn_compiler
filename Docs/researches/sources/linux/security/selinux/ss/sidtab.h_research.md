# Research: sources/linux/security/selinux/ss/sidtab.h

## Purpose

`sidtab.h` defines the SELinux SID table layout and API. It describes how SIDs map to contexts, how table nodes are sized, how initial SIDs and reverse hashes are stored, and how policy reload conversion is coordinated.

## Important APIs/Data Structures

- `struct sidtab_entry` stores the SID, context hash, `struct context`, optional string cache pointer, and reverse-hash node.
- `sidtab_node_leaf`, `sidtab_node_inner`, and `union sidtab_entry_inner` implement a radix-like, page-sized tree.
- `struct sidtab_isid_entry` stores fixed initial SID entries separately from dynamically allocated SIDs.
- `struct sidtab_convert_params` carries conversion arguments and the target sidtab.
- `struct sidtab` owns tree roots, entry count, conversion/frozen state, spinlock, optional string cache state, initial SID array, and reverse context hash.
- Inline APIs expose `sidtab_search()` and `sidtab_search_force()` as context-returning wrappers around entry search.

## Control Flow

Dynamic SIDs use `SID - (SECINITSID_NUM + 1)` as a tree index, while initial SIDs use direct fixed-array slots. The count controls how far lock-free readers may traverse. Writers allocate nodes as needed and publish count after initializing entries. Conversion and freeze fields are protected by the sidtab spinlock.

## Dependencies

The header depends on Linux spinlock types, log2 helpers, hash table declarations, SELinux `context.h`, and Kconfig values for SID table hash bits and optional SID-to-string cache sizing.

## Integration Points

`sidtab.c` implements the API. `policydb.c` loads initial SIDs into a sidtab, and `services.c` uses the table as the active policy's SID store for decisions, conversions, object labeling, and reload migration. `services.h` supplies the conversion argument type used by `sidtab_convert_params`.

## Risks

The macro-derived node dimensions must remain valid for page-sized allocations and 32-bit SID space coverage. Callers must distinguish normal searches from force searches, because invalid/unmapped contexts are normally hidden behind the unlabeled SID fallback. The optional cache API returns `-ENOENT` when disabled or invalid contexts are not cacheable.

## Test/Build Signals

Build signals include successful compilation across page sizes, SID hash widths, and cache configuration. Runtime signals include correct lookup of initial and dynamic SIDs, no out-of-bounds tree traversal near capacity, correct context fallback behavior, and stable reload conversion under concurrent SID creation.
