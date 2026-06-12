# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_local_address_space_view.h

## Purpose
`sanitizer_local_address_space_view.h` implements the local in-process version of the sanitizer `AddressSpaceView` abstraction. It lets code written for local or remote address spaces compile to direct pointer access when the target address space is the current process.

## Important APIs/Data Structures
- `LocalAddressSpaceView` is a stateless policy type.
- `Load<T>(const T *target_address, uptr num_elements = 1)` returns the input pointer as a read-only local pointer.
- `LoadWritable<T>(T *target_address, uptr num_elements = 1)` returns the input pointer as a writable local pointer.

## Control Flow
Both functions are no-ops: no validation, copying, caching, or allocation occurs. The `num_elements` argument exists to satisfy the generic `AddressSpaceView` contract but is unused by the local implementation.

## Dependencies
The header sits in namespace `__sanitizer` and assumes sanitizer integer typedefs such as `uptr` are available through includers. It intentionally avoids runtime dependencies.

## Integration Points
Templated sanitizer components that can inspect local or remote process memory instantiate with `LocalAddressSpaceView` for the normal in-process case. Remote-process support can provide a different view type without duplicating the higher-level parser or walker logic.

## Risks
Because pointers are returned directly, invalid target pointers still fault in the caller. The writable API exposes original memory, so writes are immediately visible and can mutate runtime state. The local implementation does not exercise remote-copy lifetime or overlap behavior, so code tested only with this view may miss remote-view bugs.

## Test/Build Signals
Build signals are template instantiations of address-space-aware code with this policy. Runtime tests should verify that reads and writes reflect the original objects and that generic code does not rely on remote-only copy lifetime semantics.
