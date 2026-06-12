# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/list_update_map_/entry_metadata_base.hpp

## Purpose
- Provides a storage adapter that conditionally adds update-policy metadata to list-update-map entries.

## Important APIs/Data Structures
- Primary template `lu_map_entry_metadata_base<Metadata>` holds `m_update_metadata`; the `null_type` specialization is empty.

## Control Flow
- Template specialization removes metadata storage entirely when the update policy does not need it.

## Dependencies
- Depends on `null_type` being visible from surrounding PBDS headers.
- Includes: none directly in this file.

## Integration Points
- Inherited by `lu_map_::entry` so metadata presence is decided at compile time.

## Risks
- Behavior relies on empty-base/member optimization conventions; debugging layout assumptions across specializations can be tricky.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/list_update_map_/lu_map_.hpp`.
- Macro conditions visible in the file include: PB_DS_LU_MAP_ENTRY_METADATA_BASE_HPP.
- Source size is 60 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
