# Research: sources/llvm-project/libcxx/include/__cxx03/__thread/support/external.h

## Purpose
Connects libc++ to an externally provided threading implementation.

## Important APIs/Data Structures
Includes `__external_threading`, which is expected to supply the internal libc++ threading type aliases and functions declared by the support layer.

## Control Flow
There is no local runtime logic. The header acts as an adapter point: when external threading is configured, the actual implementation is provided by the external header.

## Dependencies
Includes `__config` and `__external_threading`.

## Integration Points
Selected by `support.h` for embedders or platforms that provide their own threading ABI instead of pthread, C11, or Windows wrappers.

## Risks
The external header must exactly match libc++ internal expectations for types, function names, return conventions, and ABI. Mismatches surface as compile errors or threading runtime failures.

## Test/Build Signals
Configuration/build tests with a representative external threading provider are essential. Runtime tests should run the standard thread, mutex, condition variable, once, and TLS suites against that provider.
