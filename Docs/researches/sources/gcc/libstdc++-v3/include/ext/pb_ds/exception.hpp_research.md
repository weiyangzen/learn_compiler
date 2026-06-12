# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/exception.hpp

## Purpose
Defines the small exception hierarchy used by `pb_ds` containers to signal container-specific contract failures.

## Important APIs/Data Structures
Declared classes/structs:
- `for`
- `container_error`
- `insert_error`
- `join_error`
- `resize_error`
Primary functions/methods:
- `container_error`
- `__throw_container_error`
- `__throw_insert_error`
- `__throw_join_error`
- `__throw_resize_error`

## Control Flow
- Key entry points in this file are `container_error, __throw_container_error, __throw_insert_error, __throw_join_error, __throw_resize_error`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- `bits/c++config.h` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `stdexcept` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `cstdlib` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.

## Integration Points
Public `pb_ds` containers throw these exceptions from join/insert/resize contract checks, so user code sees this header as part of the stable API surface rather than a purely internal detail.

## Risks
- Because these are public policy or API headers, signature changes would ripple into user code and not just internal detail instantiations.

## Test/Build Signals
- Error signaling is header-defined here, so build/test coverage should include negative paths such as failed joins or invalid resize requests.
