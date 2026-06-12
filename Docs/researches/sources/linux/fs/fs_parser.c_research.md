# Research: sources/linux/fs/fs_parser.c

## Purpose
`fs_parser.c` implements the generic parameter parsing helpers used by the mount API and filesystem `fs_context` setup paths. It maps user-provided keys and typed values onto filesystem-specific `fs_parameter_spec` descriptors, performs common conversions, and supplies path lookup support for parameters that refer to files or block devices.

## Important APIs and Data Structures
The central API is `__fs_parse()`, which accepts a parser log, a descriptor array, a `struct fs_parameter`, and fills `struct fs_parse_result`. It returns the matched option id, `-ENOPARAM` for ignored unknowns, or parse errors. Helper converters include `fs_param_is_bool`, `fs_param_is_u32`, `fs_param_is_s32`, `fs_param_is_u64`, `fs_param_is_enum`, `fs_param_is_string`, `fs_param_is_fd`, `fs_param_is_file_or_string`, `fs_param_is_uid`, and `fs_param_is_gid`. `lookup_constant()` searches `struct constant_table` values. `fs_lookup_param()` resolves string or filename parameters to `struct path`, optionally requiring a block device.

## Control Flow
Parsing starts in `__fs_parse()`, zeroes `result->uint_64`, then calls `fs_lookup_key()` to match the key and identify negated `no<flag>` forms allowed by `fs_param_neg_with_no`. Flag descriptors accept only `fs_value_is_flag` and become boolean results; non-flag descriptors dispatch through the descriptor's conversion function pointer. Conversion helpers validate the incoming `fs_value_is_*` type, handle optional empty values when `fs_param_can_be_empty` is present, and populate the relevant result union member.

## Dependencies
This file depends on the mount API types from `linux/fs_context.h` and `linux/fs_parser.h`, VFS path lookup via `filename_lookup()`, user namespace id conversion via `make_kuid()`/`make_kgid()`, and logging helpers from `internal.h`.

## Integration Points
Filesystems pass their option tables into this parser from `vfs_parse_fs_param()` call chains, including `fsconfig(2)` handling in `fsopen.c`. Exported symbols make the conversion helpers available to filesystem modules. `fs_lookup_param()` bridges parsed mount parameters into VFS `struct path` objects.

## Risks
Descriptor ordering and duplicate names matter because `fs_lookup_key()` can choose a same-name flag or value parameter depending on the provided value type. Negated flags only work when explicitly opted in. Incorrect `p->data` interpretation can affect numeric bases or enum tables. Path parameters must respect refcounting through `path_put()` on errors.

## Test/Build Signals
Build coverage comes from filesystem option tables using these exported helpers. `CONFIG_VALIDATE_FS_PARSER` enables duplicate-name validation via `fs_validate_description()`. Runtime signals include mount/fsconfig error logs from `inval_plog()`, `warn_plog()`, and `errorf()`.
