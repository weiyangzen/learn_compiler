# Research: sources/llvm-project/libcxx/include/__pstl/backend_fwd.h

## Purpose
Defines the PSTL backend configuration model and forward-declares all backend algorithm customization points. It is the central contract that concrete backends satisfy.

## Important APIs/Data Structures
Key types are `__backend_configuration`, backend tags `__default_backend_tag`, `__serial_backend_tag`, `__std_thread_backend_tag`, `__libdispatch_backend_tag`, and `__current_configuration`. It forward-declares algorithm structs such as `__find_if`, `__for_each`, `__merge`, `__stable_sort`, `__transform`, `__transform_reduce`, `__count`, `__equal`, and `__is_sorted`.

## Control Flow
Preprocessor selection builds `__current_configuration` as a stack: selected concrete backend first, default backend second. If no known backend macro is set, preprocessing emits an invalid-configuration error.

## Dependencies
Uses only `__config` and macro hygiene, guarded by C++17 mode.

## Integration Points
Concrete backend headers specialize the forward-declared structs. `dispatch.h` scans `__current_configuration` to find the first implemented specialization.

## Risks
The signatures are documented in comments, so signature drift between comments and implementations is possible. Adding an algorithm requires updating this contract and all dispatch expectations.

## Test/Build Signals
Compile tests should verify valid backend macro selection, invalid macro rejection, and algorithm instantiation coverage across each declared customization point.
