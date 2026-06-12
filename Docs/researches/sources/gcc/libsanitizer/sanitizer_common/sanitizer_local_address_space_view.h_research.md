# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_local_address_space_view.h

## Purpose
This header provides the in-process implementation of the `AddressSpaceView` concept used by sanitizer code that can operate either on local objects or on structures loaded from another process. In the local case, memory access is a zero-copy no-op.

## Important APIs/data structures
- `struct LocalAddressSpaceView`
- `template <typename T> static const T *Load(const T *target_address, uptr num_elements = 1)`
- `template <typename T> static T *LoadWritable(T *target_address, uptr num_elements = 1)`

## Control flow
- Both `Load` and `LoadWritable` simply return the passed pointer because the target address space is the current address space.
- The interface shape matches remote-address-space implementations so templated code can switch behavior at compile time without runtime branching.
- The comments define semantic expectations around writable overlapping ranges and returned-memory lifetime, even though the local implementation itself does not allocate or copy.

## Dependencies
- Relies on `uptr` being available through prior includes from users; this header itself intentionally stays minimal.
- Depends conceptually on an external `AddressSpaceView` protocol used by templated sanitizer code.

## Integration points
- Used by sanitizer components that parse metadata structures either locally or out-of-process.
- Allows code sharing between local and remote readers by making address-space access a template parameter.

## Risks
- The file assumes callers include the necessary sanitizer integer typedefs first; it is not self-sufficient.
- Because writable loads just return the original pointer, callers must already obey aliasing and lifetime rules of the underlying object.

## Test/build signals
- Header-only behavior is trivial; successful instantiation in code that also uses remote views is the primary signal.
- The interface documentation is more important than runtime checks here because the implementation intentionally does not guard misuse.
