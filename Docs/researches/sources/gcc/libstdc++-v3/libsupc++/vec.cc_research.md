# Research: sources/gcc/libstdc++-v3/libsupc++/vec.cc

## Purpose
Implements the low-level C++ ABI helpers for allocating, constructing, destroying, and deallocating arrays created through `new[]`. The file also provides ARM EABI wrapper entry points that adapt the generic `__cxa_vec_*` helpers to the ARM ABI's cookie layout.

## Important APIs/Data Structures
- `uncatch_exception`: RAII helper that temporarily removes the active exception from the caught stack so cleanup code can run while preserving unwinding state.
- `compute_size(element_count, element_size, padding_size)`: overflow-checked byte-count computation for array allocation.
- `__cxa_vec_new`, `__cxa_vec_new2`, `__cxa_vec_new3`: allocate storage, write array cookies, then invoke element constructors.
- `__cxa_vec_ctor`, `__cxa_vec_cctor`, `__cxa_vec_dtor`, `__cxa_vec_cleanup`, `__cxa_vec_delete`, `__cxa_vec_delete2`, `__cxa_vec_delete3`: core element lifecycle operations.
- ARM-only wrappers such as `__aeabi_vec_new_cookie`, `__aeabi_vec_dtor_cookie`, and `__aeabi_vec_delete3`.

## Control Flow
Allocation paths compute the total byte size, call the supplied allocator, optionally store element count and element size cookies, and then dispatch to `__cxa_vec_ctor`. Construction and copy-construction walk elements from front to back. Destruction walks backward. If a constructor throws, the file switches the runtime back into an uncaught state, cleans up already-built elements, deallocates storage, and rethrows. `__cxa_vec_cleanup` is the hard-fail path used during unwinding and calls `std::terminate()` if any destructor throws.

## Dependencies
Depends on `<cxxabi.h>` for ABI types, `<new>` for allocation hooks, `<exception>` and `bits/exception_defines.h` for exception machinery, and `unwind-cxx.h` for the runtime exception state structures used by `uncatch_exception`.

## Integration Points
These symbols are part of libsupc++/libstdc++ runtime support and are called by compiler-generated code for array `new[]` and `delete[]`. The ARM EABI block is only compiled when `__arm__` and `__ARM_EABI__` are defined, exposing the ARM-specific ABI entry points expected by that target.

## Risks
Cookie layout and pointer adjustment are ABI-sensitive; any mismatch corrupts deallocation. Overflow handling is explicit but only at the byte-count computation boundary. Exception cleanup is subtle because it mutates runtime unwind state. The ARM wrappers duplicate assumptions about a two-word cookie and must stay synchronized with the generic helpers.

## Test/Build Signals
The file is runtime code, not a standalone test. Build signals are the target guards around the ARM section and the use of configurable allocator/deallocator callbacks in `__cxa_vec_new2/3` and `__cxa_vec_delete2/3`, which are typical hooks exercised by ABI and exception-handling tests.
