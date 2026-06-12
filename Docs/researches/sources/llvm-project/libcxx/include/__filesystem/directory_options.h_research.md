# Research: sources/llvm-project/libcxx/include/__filesystem/directory_options.h

## Purpose
This header defines directory traversal options for filesystem directory iterators.

## Important APIs/Data Structures
It defines `enum class directory_options : unsigned char` with `none`, `follow_directory_symlink`, and `skip_permission_denied`. Inline bitwise and compound assignment operators make it a bitmask type.

## Control Flow
There is no runtime control flow beyond bitwise casts. The declarations are gated on C++17.

## Dependencies
It depends only on `<__config>`.

## Integration Points
`directory_iterator` and `recursive_directory_iterator` constructors accept this type and pass it to exported stream/recursion implementations.

## Risks
Underlying bit width and values are part of the ABI/API contract. Permission-denied behavior is implemented elsewhere, so option interpretation must stay consistent.

## Test/Build Signals
Compile tests should verify bitwise operators and availability. Filesystem runtime tests should exercise symlink-following and permission-denied skipping.
