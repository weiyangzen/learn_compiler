# Research: sources/gcc/libstdc++-v3/src/c++17/fs_path.cc

## Purpose
This file implements `std::filesystem::path` storage, parsing, mutation, normalization, comparison, hashing, and `filesystem_error` message/path retention for libstdc++.

## Important APIs/data structures
- `path::_Parser` tokenizes a native pathname into root-name, root-directory, and filename components, tracking offsets into the underlying string.
- `path::_List::_Impl` is the low-level variable-capacity component buffer; it stores `_Cmpt` objects inline after the header and packs `_Type` bits into the owning pointer.
- `path::_List` manages component storage, copy/assignment, reserve, erase, and compact single-component representations.
- Core mutators implemented here include `operator=`, `operator/=`, `_M_append`, `operator+=`, `_M_concat`, `remove_filename`, `replace_filename`, and `replace_extension`.
- Query/algorithm members include `compare`, `root_name`, `root_directory`, `root_path`, `relative_path`, `parent_path`, `has_*` predicates, `lexically_normal`, `lexically_relative`, `lexically_proximate`, `_M_find_extension`, and `_M_split_cmpts`.
- Non-member integration points in this file are `hash_value(path)` and `filesystem_error::_Impl`, plus `filesystem_error` constructors/accessors.

## Control flow
The implementation uses a dual representation:
- simple paths can remain as a raw pathname plus a single `_Type`;
- multi-component paths allocate a `_List::_Impl` containing `_Cmpt` entries with substring views and offsets.

Parsing starts in `_Parser::root_path`, which identifies POSIX root directories, optional Cygwin `//host` root-names, and Windows disk designators. `_Parser::next` then skips separators and yields filename components, including empty trailing components when a non-root separator terminates the path.

Mutating append/concat paths follow a common pattern:
- compute whether the right-hand side replaces the current path or extends it;
- reserve string/component capacity up front;
- update `_M_pathname`;
- rebuild or extend `_M_cmpts` with strong exception-safety where practical, restoring prior state on failure.
There are separate Windows and POSIX branches because root-name/root-directory semantics differ materially.

`lexically_normal` iterates over parsed path elements and rewrites them per the standard algorithm: normalize separators, remove `.`, collapse `name/..` pairs, preserve unresolved leading `..` where required, strip trailing separators after `..`, and emit `"."` if normalization empties the path.

`lexically_relative` compares roots and absoluteness, finds the first mismatch, counts how many `..` components are needed to back out of `base`, and appends the unmatched suffix from `*this`. `lexically_proximate` falls back to the original path when relative resolution fails.

`filesystem_error::_Impl` stores `path1`, `path2`, and a prebuilt `what` string derived from UTF-8 path renderings so later `what()` calls do not depend on transient formatting state.

## Dependencies
- Standard headers: `<filesystem>`, `<algorithm>`, `<array>`, `<new>`.
- Internal allocation/utility headers: `<bits/stl_uninitialized.h>` and `<ext/numeric_traits.h>`.
- Compile-time platform behavior depends on `_GLIBCXX_FILESYSTEM_IS_WINDOWS` and `SLASHSLASH_IS_ROOTNAME`.

## Integration points
- Serves as the lexical/path-manipulation substrate for higher-level filesystem operations in `fs_ops.cc`.
- `hash_value` matches path equality semantics by hashing component iteration rather than the raw pathname.
- `filesystem_error` here is the concrete exception type thrown throughout filesystem operations and iterators.
- Conversion helper `_S_convert_loc` bridges locale-sensitive char-to-wide path conversion when wide-character support is enabled.

## Risks
- The file uses custom packed-pointer storage and manual placement-new lifetime management; memory-safety bugs would likely be subtle and representation-specific.
- Windows and POSIX append/concat semantics diverge heavily, increasing cross-platform regression risk.
- Many mutators handle self-references and references into internal component storage explicitly; missing one aliasing case would create dangling-view bugs.
- Lexical normalization and relative-path logic are specification-heavy and sensitive to empty components, trailing separators, and root-name corner cases.

## Test/build signals
- There are many `__glibcxx_assert` checks around component invariants, capacity assumptions, and parser behavior.
- Several comments reference standard wording and defect reports, indicating spec-compatibility-driven implementations.
- Conditional code for wide-character conversion, Windows disk designators, and Cygwin-style root names implies the need for platform-matrix tests rather than a single canonical behavior set.
