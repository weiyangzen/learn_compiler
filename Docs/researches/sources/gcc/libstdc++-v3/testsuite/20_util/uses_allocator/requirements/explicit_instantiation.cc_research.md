# Research: sources/gcc/libstdc++-v3/testsuite/20_util/uses_allocator/requirements/explicit_instantiation.cc

## Purpose
This compile-time test validates `uses_allocator` detection or allocator-aware construction using `static_assert`, explicit instantiation, or successful parsing in c++11 mode.

## Important APIs/Data Structures
Primary headers: `<memory>`. Local test data structures and helpers include structs `uses_allocator`.

## Control Flow
The file has no runtime control path; translation succeeds or fails based on template instantiation alone. The test relies on successful declaration, overload resolution, or explicit instantiation rather than a deep runtime sequence.

## Dependencies
The source depends on `<memory>`. It is gated for c++11.

## Integration Points
It sits at the boundary between allocator traits, tuple/pair/container construction helpers, and user-defined types that opt in or out of allocator-aware construction.

## Risks
The main risk is false confidence from a narrow regression case: the file typically locks one rule or bug number, not the whole feature surface.

## Test/Build Signals
The testsuite directive is `compile` in c++11 mode. A pass means the translation unit compiles cleanly with the selected language mode. Explicit template instantiation is used as a build signal that required declarations are complete and well-formed.
