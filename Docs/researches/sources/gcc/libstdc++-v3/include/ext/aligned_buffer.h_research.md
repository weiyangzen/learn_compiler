# Research: sources/gcc/libstdc++-v3/include/ext/aligned_buffer.h

## Purpose
This header provides small POD storage wrappers that reserve correctly aligned raw bytes for later placement construction. It exists so libstdc++ internals can store objects without immediately constructing them.

## Important APIs/Data Structures
- `__gnu_cxx::__aligned_membuf<_Tp>`: member-oriented aligned storage for `_Tp`.
- `__gnu_cxx::__aligned_buffer<_Tp>`: either an alias to `__aligned_membuf<_Tp>` in the inline-version ABI, or a separate complete-object aligned buffer in the old ABI.
- `_M_storage[sizeof(_Tp)]`: the raw byte array.
- `_M_addr()` and `_M_ptr()`: helpers returning `void*`/`_Tp*` views of the buffer.

## Control Flow
- There is no runtime algorithm; the file is almost entirely compile-time layout control.
- For member storage, alignment is chosen to match how `_Tp` would be aligned as a class member. The EDG special case uses a wrapper struct because of an older front-end alignment bug.
- In inline-version builds, `__aligned_buffer` is just a type alias to `__aligned_membuf`.
- In non-inline-version builds, `__aligned_buffer` remains a distinct type using complete-object alignment to preserve ABI for older libstdc++ users.

## Dependencies
- `<type_traits>` for C++11-and-later support.
- Compiler alignment support through `alignas` and `__alignof__`.
- ABI-selection macro `_GLIBCXX_INLINE_VERSION`.

## Integration Points
- Used by container and shared-state internals that need uninitialized storage, including the comments' references to `forward_list`, `future`, `shared_ptr`, and hashtable internals.
- Supports placement-new construction and allocator-based `construct` calls elsewhere in the library.

## Risks
- The distinction between member alignment and complete-object alignment is subtle; using the wrong wrapper can change layout or break ABI-sensitive code.
- These wrappers do not manage object lifetime. Callers must construct and destroy `_Tp` correctly.
- Returning typed pointers from raw storage assumes the caller obeys placement-new and aliasing rules.

## Test/Build Signals
- Only enabled for `__cplusplus >= 201103L`; otherwise the header emits the standard C++0x warning path.
- ABI behavior changes based on `_GLIBCXX_INLINE_VERSION`, so compatibility testing needs to cover both ABI modes if the library supports them.
- The primary build signal is successful compilation on targets where member alignment differs from complete-object alignment.
