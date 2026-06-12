# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.nonmember/swap.pass.cpp

## Purpose
Tests nonmember `swap(path&, path&)`.

## Important APIs/Data Structures
`std::filesystem::swap(path&, path&) noexcept`, member `path::swap`, ADL behavior, and allocation counters.

## Control Flow
The test swaps two paths via the nonmember function, checks both values exchanged, and verifies the signature/noexcept contract.

## Dependencies
Depends on filesystem, type traits, assertions, `test_macros.h`, and allocation counters.

## Integration Points
Provides the standard nonmember wrapper around efficient path member swap.

## Risks
The wrapper must use member swap semantics and remain noexcept without allocating.

## Test/Build Signals
Runtime value checks and static assertions validate the nonmember swap API.
