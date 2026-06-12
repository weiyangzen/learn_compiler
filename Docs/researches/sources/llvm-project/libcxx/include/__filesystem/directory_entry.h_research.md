# Research: sources/llvm-project/libcxx/include/__filesystem/directory_entry.h

## Purpose
This header implements `std::filesystem::directory_entry`, a cached path-plus-status object returned by directory iterators and usable for direct filesystem queries.

## Important APIs/Data Structures
Public APIs include construction from `path`, assignment, `replace_filename`, `refresh`, `path`, implicit path conversion, type predicates, `file_size`, `hard_link_count`, `last_write_time`, `status`, `symlink_status`, comparison, and stream insertion. Internally it stores `path __p_` and `__cached_data` with file size, link count, write time, permissions, file type, and `_CacheType`.

## Control Flow
Constructors and mutators refresh cached data through exported `__do_refresh`. Query methods route to cached data when valid or call filesystem operation helpers (`__status`, `__symlink_status`, `__file_size`, etc.) otherwise. `__handle_error` either writes an `error_code` or throws `filesystem_error`, optionally allowing missing paths.

## Dependencies
It depends on file status/time/type, filesystem operations, path, permissions, filesystem errors, system error types, move utilities, and `__libcpp_unreachable`.

## Integration Points
`directory_iterator` and `recursive_directory_iterator` are friends and assign iterator-provided cached metadata through `__assign_iter_entry`.

## Risks
Cache state transitions are subtle, especially symlink versus non-symlink status and refresh versus iterator-provided partial metadata. Error-code overloads must not throw.

## Test/Build Signals
Tests should cover cached and uncached queries, broken symlinks, missing files, directory size errors, write-time sentinel handling, iterator-assigned entries, and throwing versus `error_code` overloads.
