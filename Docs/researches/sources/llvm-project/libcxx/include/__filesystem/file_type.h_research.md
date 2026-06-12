# Research: sources/llvm-project/libcxx/include/__filesystem/file_type.h

## Purpose
This header defines the filesystem object type enumeration used by status queries and predicates.

## Important APIs/Data Structures
It defines `enum class file_type : signed char` with `none`, `not_found`, `regular`, `directory`, `symlink`, `block`, `character`, `fifo`, `socket`, and `unknown`.

## Control Flow
There is no runtime logic. The enum is available in C++17 and later.

## Dependencies
It depends only on `<__config>`.

## Integration Points
`file_status`, `directory_entry`, and `operations.h` predicates use `file_type` to represent platform stat results.

## Risks
On Windows, comments note some kinds are never identified. Numeric values are visible through comparisons and potentially ABI expectations.

## Test/Build Signals
Tests should cover predicate mapping for each type and platform-specific behavior for unsupported Windows file kinds.
