# Research: sources/llvm-project/libsycl/src/detail/offload/offload_utils.hpp

## Purpose
This header declares and defines common helpers for libsycl-to-liboffload calls: error checking, exception conversion, enum conversion, and compile-time info descriptor mapping.

## Important APIs/Data Structures
Key functions are `stringifyErrorCode`, `formatCodeString`, `isFailed`, `checkAndThrow`, `callNoCheck`, `callAndThrow`, `convertBackend`, `convertDeviceTypeToOL`, `convertDeviceTypeToSYCL`, and `getOlAllocType`. `info_ol_mapping` plus `map_info_desc` maps SYCL info descriptors to liboffload info enum constants at compile time.

## Control Flow
Call sites can either invoke `callNoCheck` and handle errors manually or use `callAndThrow`, which calls `checkAndThrow` and raises `sycl::exception` on non-success. Info descriptor mapping builds a tuple of typed entries and selects the one matching the descriptor type.

## Dependencies
The header depends on SYCL backend, exception, device type, USM allocation headers, and `OffloadAPI.h`. It also uses standard library facilities such as strings, tuples, and forwarding through included headers or transitive dependencies.

## Integration Points
Nearly every listed libsycl runtime file uses this utility layer to access liboffload safely. Platform/device info queries and USM allocation rely on its descriptor and enum mappings.

## Risks
`formatCodeString` dereferences the `ol_result_t` object, so it assumes failed results are non-null structured error values and that `OL_SUCCESS` is only passed around for success. `map_info_desc` produces compile-time errors when a descriptor is not listed, which is useful but can be abrupt during extension work.

## Test/Build Signals
The utility functions are indirectly covered by all runtime tests that touch liboffload. Compile failures in descriptor mappings are a strong signal when adding new SYCL info queries.
