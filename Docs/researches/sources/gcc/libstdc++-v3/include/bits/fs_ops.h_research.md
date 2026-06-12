# Research: sources/gcc/libstdc++-v3/include/bits/fs_ops.h

## Purpose
`fs_ops.h` declares the free-function operational surface of libstdc++ `<filesystem>`. It is the layer that turns `path`, `file_status`, and option enums into concrete filesystem actions such as copying, creating directories, querying metadata, canonicalizing paths, and removing trees.

## Important APIs/Data Structures
- Path normalization and resolution: `absolute`, `canonical`, `weakly_canonical`, `relative`, `proximate`, `read_symlink`, `temp_directory_path`, `current_path`.
- File and directory mutation: `copy`, `copy_file`, `copy_symlink`, `create_directories`, `create_directory`, `create_hard_link`, `create_symlink`, `rename`, `resize_file`, `permissions`, `last_write_time`.
- Status/metadata queries: `status`, `symlink_status`, `exists`, `equivalent`, `file_size`, `hard_link_count`, `space`, `is_empty`.
- Removal APIs: `remove` and `remove_all`.
- Inline adapters for type predicates: `is_directory`, `is_regular_file`, `is_symlink`, `is_other`, `is_block_file`, `is_character_file`, `is_fifo`, `is_socket`.

## Control Flow
- Many overloads follow the standard libstdc++ pattern of pairing throwing overloads with `error_code&` overloads that suppress exceptions.
- A substantial amount of control flow is encoded inline as adapters:
  `exists(path)` calls `status(path)`, `exists(path, ec)` clears the error when a known status is obtained, and type predicates delegate to `status` or `symlink_status` as appropriate.
- Convenience overloads funnel toward more explicit forms, e.g. `copy(from, to)` delegates to `copy(..., copy_options::none)`, and `permissions(path, perms, ec)` delegates to the four-argument form with `perm_options::replace`.
- Tree-removal and canonicalization behavior is declared here but implemented out of line; the header indicates that higher-level algorithms use iterator/path/status primitives rather than introducing new object types.

## Dependencies
- Depends on prior filesystem declarations from `fs_fwd.h`, especially `path`, `file_status`, `copy_options`, `perms`, `perm_options`, `space_info`, and `file_time_type`.
- Uses `<cstdint>` for `uintmax_t`.
- Indirectly integrates with platform syscalls and runtime library code in out-of-line implementations not shown in this header.

## Integration Points
- `directory_entry` in `fs_dir.h` delegates most of its observers to these operations.
- `path` results from `fs_path.h` are the primary operands for this API.
- Error handling is standardized through `std::error_code` and `filesystem_error`, allowing higher-level library code to choose throwing or non-throwing behavior.
- Recursive traversal and removal routines connect to `remove_all`, which is explicitly friended from `recursive_directory_iterator`.

## Risks
- Throwing and non-throwing overloads must remain behaviorally aligned; drift can create subtle standards or user-visible inconsistencies.
- Inline helpers assume `status`/`symlink_status` classify missing or unknown files correctly; if that contract slips, many predicates become wrong at once.
- `relative`/`proximate` default to `current_path()`, so environment dependence is built into the API surface and can complicate deterministic tests.
- Operations such as `permissions`, `rename`, and `resize_file` are platform-sensitive and likely to have divergent edge cases on POSIX vs. Windows implementations.

## Test/Build Signals
- Available only for C++17 and newer.
- `[[nodiscard]]` is used heavily, signaling that ignored return values are considered suspicious for many operations.
- The header’s structure mirrors the standard API closely, so conformance testing around overload sets, `error_code` handling, and path predicate correctness is especially relevant.
