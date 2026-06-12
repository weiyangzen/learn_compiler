# Research: sources/llvm-project/libcxx/src/vector.cpp

## Purpose
Provides legacy out-of-line throw helpers for `std::vector` ABI compatibility.

## Important APIs/Data Structures
Defines `__vector_base_common<true>` under availability guards and its `__throw_length_error` and `__throw_out_of_range` methods.

## Control Flow
When enabled by `_LIBCPP_AVAILABILITY_MINIMUM_HEADER_VERSION < 15`, each helper directly calls the corresponding libc++ throw helper with the component name `vector`.

## Dependencies
Depends on `<vector>` and exception throw helpers available through libc++ headers.

## Integration Points
Preserves symbols expected by older libc++ headers or binaries while newer headers may no longer declare this struct.

## Risks
Incorrect availability guards can remove needed ABI symbols or define obsolete ones in incompatible configurations.

## Test/Build Signals
Signals include vector length/out-of-range tests, ABI list checks, and deployment-target builds around header version 15.
