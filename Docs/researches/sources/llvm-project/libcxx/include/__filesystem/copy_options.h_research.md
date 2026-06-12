# Research: sources/llvm-project/libcxx/include/__filesystem/copy_options.h

## Purpose
This header defines the filesystem copy behavior bitmask used by `std::filesystem::copy` and `copy_file`.

## Important APIs/Data Structures
It defines `enum class copy_options : unsigned short` with standard options such as `skip_existing`, `overwrite_existing`, `recursive`, symlink handling, directory-only mode, link creation, and internal `__in_recursive_copy`. It also defines bitwise operators and compound assignments.

## Control Flow
There is no runtime control flow beyond inline bitwise conversions. The API is gated on C++17 and lives in the filesystem namespace.

## Dependencies
It depends only on `<__config>`.

## Integration Points
`operations.h` passes `copy_options` through public inline wrappers to exported filesystem copy implementations.

## Risks
Bit values are ABI/API-visible. `operator~` returns all bits of the underlying type, so implementation code must mask invalid combinations where needed.

## Test/Build Signals
Compile tests should verify C++17 availability, bitwise combinations, compound operators, and that internal `__in_recursive_copy` does not collide with public bits.
