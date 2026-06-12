# Research: sources/llvm-project/libcxx/src/filesystem/path.cpp

## Purpose
This file implements out-of-line `std::filesystem::path` behavior: extension replacement, path decomposition, lexical normalization, lexical relative/proximate computation, comparison, hashing, iterators, and Windows narrow/wide conversion helpers. It is the main consumer of the local `PathParser` state machine.

## Important APIs and Data Structures
Important member implementations include `path::replace_extension`, `__root_name`, `__root_directory`, `__root_path_raw`, `__relative_path`, `__parent_path`, `__filename`, `__stem`, `__extension`, `lexically_normal`, `lexically_relative`, `__compare`, `begin`, `end`, and iterator increment/decrement. Non-member `hash_value(const path&)` combines hashes of parsed path elements. Windows builds also define `__wide_to_char` and `__char_to_wide`.

The file uses `PathParser`, `string_view_t`, `PathPartKind`, and local comparison helpers. `PathPartKind` classifies parsed elements into root separator, filename, dot, dot-dot, trailing separator, or none for normalization.

## Control Flow
Decomposition functions create a `PathParser` at the beginning or end and consume root-name/root-directory states to return views into `__pn_`. `replace_extension` removes the old extension from the native string, inserts a dot if needed, and appends the replacement.

`lexically_normal` parses all components, uses a vector as a stack, removes filename components before `..`, preserves leading `..` where appropriate, handles dot and trailing separators, inserts `"."` for empty normalized paths, then rebuilds a preferred path. `lexically_relative` first checks root-name/root-directory compatibility, skips the shared prefix, counts remaining base elements, emits the needed `..` components, and appends the unmatched suffix of the target path.

Comparison is staged by root name, root directory, relative elements, and end state. Iterators store the current parser state and raw entry, reconstruct a `PathParser` on increment/decrement, and stash the current element as a `path`.

## Dependencies
The file includes `<filesystem>`, `<vector>`, and local `error.h` and `path_parser.h`. It relies on `__hash_combine`, `hash<string_view_t>`, path internals like `__pn_`, `__reserve`, and `__assign_view`, and Windows conversion APIs when `_LIBCPP_WIN32API` is defined.

## Integration Points
The parser-visible behavior here must match the inline path API in `<filesystem>`. `operations.cpp` depends on `lexically_normal` and path decomposition for canonicalization and copy path construction. `hash_value` integrates path objects with unordered containers. Iterator state values intentionally mirror `PathParser::ParserState`.

## Risks
Path parsing is sensitive to platform separators, Windows drive and UNC root names, trailing separator representation, and root-only paths. The normalization stack must preserve standard-required corner cases such as empty input, root plus `..`, and trailing separators after removed components. Windows code-page conversion can fail with illegal byte sequences and depends on current file API mode.

## Test and Build Signals
Tests should exercise root-name/root-directory decomposition, filenames containing dots, `.`/`..` normalization, paths ending in separators, relative paths across incompatible roots, comparisons, hashing equivalence, bidirectional iteration, and Windows narrow/wide conversions. Build signals include successful compilation with and without `_LIBCPP_WIN32API`.
