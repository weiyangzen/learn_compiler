# Research: sources/gcc/libstdc++-v3/include/experimental/bits/fs_ops.h

## Purpose
This header declares the operational filesystem API for libstdc++’s experimental filesystem TS. It complements the forward and directory headers by exposing free functions for path normalization, copying, creation, deletion, metadata queries, and environment interaction.

## Important APIs/Data Structures
The API surface is broad and includes `absolute`, `canonical`, `copy`, `copy_file`, `copy_symlink`, `create_directories`, `create_directory`, `create_directory_symlink`, `create_hard_link`, `create_symlink`, `current_path`, `equivalent`, `exists`, `file_size`, `hard_link_count`, the `is_*` classification functions, `last_write_time`, `permissions`, `read_symlink`, `remove`, `remove_all`, `rename`, `resize_file`, `space`, `status`, `symlink_status`, `system_complete`, and `temp_directory_path`. It also defines a set of inline convenience overloads such as `copy(from, to)`, `exists(path)`, and the simple `is_*` wrappers that forward through `status` or `symlink_status`.

## Control Flow
Most of the file is declarations, but the inline helpers reveal important semantics. `exists(const path&, error_code&)` calls `status`, clears the error code if the resulting status is known, and returns false when status is unknown or `not_found`. The `is_*` path overloads all reduce to `status` or `symlink_status` followed by a pure `file_status` classifier. Simpler overloads for `copy` and `copy_file` normalize to the full option-bearing overloads with `copy_options::none`.

## Dependencies
The only direct include is `<cstdint>`, but the file assumes `path`, `file_status`, `copy_options`, `perms`, `space_info`, `file_time_type`, and `error_code` have already been declared, typically by `fs_fwd.h`. It is also gated to C++11 and later and belongs to the experimental filesystem TS.

## Integration Points
This header is the main function-declaration companion to `fs_fwd.h` and works alongside `fs_dir.h`, whose `directory_entry` methods forward into some of these operations. The API design follows TS conventions closely, including paired throwing and `error_code`-based overloads, and it expects out-of-line implementation in the filesystem TS library.

## Risks
The large overload surface increases the chance of inconsistent semantics between throwing and non-throwing forms. The inline wrappers around `status` and `symlink_status` also mean any bug in those core functions propagates widely. Because this is the TS version under `experimental`, there is additional risk of divergence from later standard filesystem behavior.

## Test/Build Signals
The file is mostly declarative, so build validation depends on the matching compiled implementation being present, typically via `-lstdc++fs`. Useful tests should check both exception-throwing and `error_code` overloads, path-versus-status classification helpers, and normalization functions such as `absolute` and `canonical`. The presence of many `[[__nodiscard__]]` annotations is also a signal that the API expects callers to inspect results carefully.
