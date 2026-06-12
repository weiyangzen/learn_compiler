# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.query/tested_in_path_decompose.pass.cpp

## Purpose
Documents that path query observers are covered by the path decomposition test.

## Important APIs/Data Structures
`has_root_path`, `has_root_name`, `has_root_directory`, `has_relative_path`, `has_parent_path`, `has_filename`, `has_stem`, `has_extension`, `is_absolute`, and `is_relative`.

## Control Flow
The file contains a minimal `main`; it exists as a test-suite marker pointing maintainers to `path.decompose.pass.cpp` for substantive query coverage.

## Dependencies
No headers are included in this marker file; it is still gated to C++17-and-later filesystem modes.

## Integration Points
Prevents duplicated query tests while preserving a file at the standard section location.

## Risks
Coverage can become stale if decomposition tests stop validating query observers.

## Test/Build Signals
Build success of the marker plus the referenced decomposition test provide the effective signal.
