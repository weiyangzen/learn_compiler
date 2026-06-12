# Research: sources/gcc/libstdc++-v3/src/filesystem/path.cc

## Purpose
Implements the experimental filesystem `path` type and related error formatting logic. It handles component splitting, root-name/root-directory detection, extension replacement, comparison, hashing, locale-based character conversion, and generation of human-readable `filesystem_error` messages.

## Important APIs/Data Structures
Important members are `path::remove_filename`, `replace_filename`, `replace_extension`, `compare`, `root_name`, `root_directory`, `root_path`, `relative_path`, `parent_path`, the `has_*` queries, `_M_find_extension`, `_M_split_cmpts`, `_M_add_root_name`, `_M_add_root_dir`, `_M_add_filename`, `_M_trim`, and `_S_convert_loc`. Non-members include `fs::hash_value` and `filesystem_error::_M_gen_what`.

## Control Flow
The core flow is string-to-components normalization. Mutating APIs update `_M_pathname`, then call `_M_split_cmpts` to rebuild the parsed component vector. `_M_split_cmpts` scans separators, root markers, and Windows drive prefixes to classify segments into `_Root_name`, `_Root_dir`, and `_Filename` nodes. Comparison and hashing operate on normalized component ranges rather than the raw string, preserving standard path equivalence rules.

## Dependencies
It depends on `<experimental/filesystem>` and `<experimental/string_view>`, and uses locale/codecvt conversion paths when wide-character support is enabled. Platform behavior changes under `_GLIBCXX_FILESYSTEM_IS_WINDOWS` for separator and root-name handling.

## Integration Points
This file provides the parsing and normalization behavior consumed by filesystem operations in `ops.cc` and by user-facing `path` APIs. The component classification rules here determine how status and copy operations interpret roots, filenames, extensions, and equivalence.

## Risks
Risks center on normalization corner cases: redundant separators, UNC/root-name parsing, trailing separators that synthesize `.` components, extension parsing for dotfiles, and locale conversion failures. Any mismatch here propagates into equality, hashing, canonicalization, and exception diagnostics.

## Test/Build Signals
The source itself has no dg directives. Signal comes from successful library builds and filesystem/path tests that depend on stable parsing, comparison, hashing, and message formatting semantics.
