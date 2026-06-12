# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.modifiers/replace_filename.pass.cpp

## Purpose
Tests `std::filesystem::path::replace_filename`.

## Important APIs/Data Structures
`replace_filename(path const&)`, `remove_filename`, `operator/=`, `parent_path`, native observation, and allocation counters.

## Control Flow
The test replaces filenames for ordinary paths, trailing-separator cases, root paths, and empty inputs, then checks the returned reference and final native path.

## Dependencies
Depends on filesystem, strings, type traits, assertions, iterator helpers, and allocation counters.

## Integration Points
This path-level modifier underpins `directory_entry::replace_filename` and combines decomposition with append semantics.

## Risks
The operation must remove the old filename before appending the replacement, while preserving roots and separators correctly.

## Test/Build Signals
Runtime assertions confirm final path spellings and in-place return semantics.
