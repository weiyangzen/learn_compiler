# Research: sources/linux/include/linux/fs_parser.h

## Purpose
`fs_parser.h` defines the shared parser description language for filesystem mount parameters handled through `struct fs_context`.

## Important APIs/Data Structures
`struct constant_table` maps string names to numeric values. `fs_param_type` parser callbacks validate and convert values. `struct fs_parameter_spec` describes a named parameter, type, option id, flags, and auxiliary data. `struct fs_parse_result` returns negation and typed values. Public helpers include `__fs_parse()`, `fs_parse()`, `fs_lookup_param()`, `lookup_constant()`, and optionally `fs_validate_description()`. Constructor macros such as `fsparam_bool`, `fsparam_u32`, `fsparam_enum`, `fsparam_bdev`, `fsparam_uid`, and `fsparam_string_empty` build tables.

## Control Flow
A filesystem defines a spec table, receives a `struct fs_parameter`, calls `fs_parse()`, then dispatches on the returned option id and converted result.

## Dependencies
It includes `linux/fs_context.h` and references `struct path`, credentials-derived uid/gid types, and filesystem parameter values.

## Integration Points
Mount option parsing, legacy monolithic option translation, block device lookup, and filesystem-specific option tables use this header.

## Risks
Flag semantics such as `fs_param_neg_with_no` and `fs_param_can_be_empty` must match user-visible mount syntax. Bad tables can silently accept invalid options unless validation is enabled.

## Test/Build Signals
Mount option tests, negative `nofoo` parsing, enum lookup, uid/gid conversion, block-device parameters, and `CONFIG_VALIDATE_FS_PARSER` builds provide signals.
