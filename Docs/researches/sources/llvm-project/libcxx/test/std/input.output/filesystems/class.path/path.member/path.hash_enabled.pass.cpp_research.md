# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.hash_enabled.pass.cpp

## Purpose
Ensures `std::hash<std::filesystem::path>` is enabled and not poisoned.

## Important APIs/Data Structures
`std::hash<path>` and `poisoned_hash_helper.h` detection utilities.

## Control Flow
The test invokes the helper that fails if the hash specialization is disabled or incorrectly participates.

## Dependencies
Depends on `<filesystem>` and the poisoned hash test helper; disabled before C++17.

## Integration Points
Protects path use in unordered containers and supports nonmember hash coverage.

## Risks
A missing or SFINAE-disabled specialization would break standard hashability of paths.

## Test/Build Signals
Compile/runtime success confirms the specialization is available.
