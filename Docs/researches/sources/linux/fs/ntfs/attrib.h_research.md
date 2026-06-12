# Research: sources/linux/fs/ntfs/attrib.h

## Purpose
`attrib.h` declares the public attribute-management interface for the NTFS driver. It exposes search context state, runlist mapping/conversion helpers, attribute lookup and lifetime functions, record mutation helpers, resize/truncate/range operations, and convenience wrappers for walking all attributes.

## Important APIs/data structures
- `AT_UNNAMED` is declared as the external unnamed attribute sentinel.
- `struct ntfs_attr_search_ctx` is the shared lookup cursor used by `attrib.c`, attribute-list code, and callers that need repeated enumeration.
- `HOLES_NO` and `HOLES_OK` describe whether expansion should allocate real storage or permit sparse holes.
- Major declarations include runlist APIs (`ntfs_map_runlist`, `ntfs_attr_vcn_to_lcn_nolock`, `ntfs_attr_find_vcn_nolock`, `ntfs_attr_map_whole_runlist`, `ntfs_attr_vcn_to_rl`), lookup/context APIs (`ntfs_attr_lookup`, `ntfs_attr_get_search_ctx`, `ntfs_attr_put_search_ctx`), mutation APIs (`ntfs_attr_record_resize`, `ntfs_attr_add`, `ntfs_attr_record_rm`, `ntfs_attr_update_mapping_pairs`), and high-level operations (`ntfs_attr_open`, `ntfs_attr_close`, `ntfs_attr_truncate`, `ntfs_attr_fallocate`).
- `ntfs_attr_size()` is an inline helper returning resident value length or nonresident data size.
- `ntfs_attrs_walk()` is an inline enumeration wrapper around `ntfs_attr_lookup(AT_UNUSED, ...)`.

## Control flow
- Callers initialize or obtain a search context, then call `ntfs_attr_lookup` repeatedly; `ctx->is_first` determines whether the current attribute is included or skipped on the next search.
- Attribute operations generally open an attribute with `ntfs_attr_open`, use runlist/resize/mutation helpers, then release resources with `ntfs_attr_close`.
- Enumeration loops can call `ntfs_attrs_walk(ctx)` until `-ENOENT`, using `ctx->attr` after each successful iteration.

## Dependencies
- Includes `ntfs.h` and `dir.h`, so this header depends on core NTFS inode/volume/on-disk types and directory/name constants such as `I30`.
- The declarations depend on `struct ntfs_inode`, `struct ntfs_volume`, `struct attr_record`, `struct mft_record`, `struct attr_list_entry`, `struct runlist`, and `struct runlist_element`.

## Integration points
- Used by attribute-list handling, compressed I/O, inode code, bitmap/allocator-adjacent paths, and any code that needs to translate VCNs or alter NTFS attributes.
- The search context is the contract between in-MFT attribute searches and external attribute-list/extent searches.
- The truncate/fallocate/range declarations are the bridge from VFS-style file operations to NTFS-specific metadata updates.

## Risks
- `struct ntfs_attr_search_ctx` stores raw pointers into mapped MFT records; callers must respect the lifetime rules enforced by `ntfs_attr_put_search_ctx` and reinitialization.
- `ntfs_attr_size()` trusts on-disk record fields; callers need prior record validation when reading untrusted media.
- The inline walker returns `-1` only in the comment, but the actual helper returns `ntfs_attr_lookup` status; users should handle real negative errno values.

## Test/build signals
- Build coverage should confirm every prototype matches its implementation in `attrib.c` and any cross-file callers.
- Tests should exercise search context reuse, `AT_UNNAMED` matching, `ntfs_attrs_walk` enumeration, and public resize/range APIs from inode/file-operation paths.
