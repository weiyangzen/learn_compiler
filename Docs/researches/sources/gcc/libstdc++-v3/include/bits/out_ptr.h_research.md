# Research: sources/gcc/libstdc++-v3/include/bits/out_ptr.h

## Purpose
This header implements the C++23 `std::out_ptr` and `std::inout_ptr` smart-pointer adaptors. They let C APIs that fill raw output-pointer parameters interoperate with C++ raw pointers, `unique_ptr`, and selected `shared_ptr` forms while preserving reset/release semantics.

## Important APIs/Data Structures
- `out_ptr_t<_Smart, _Pointer, _Args...>` adapts a smart pointer or raw pointer to an output-pointer parameter. It clears or prepares the target on construction and finalizes ownership transfer in its internal `_Impl` destructor.
- `inout_ptr_t<_Smart, _Pointer, _Args...>` is the reuse-capable variant. It preserves the current pointee when appropriate and is forbidden for `shared_ptr`.
- `_Impl` is the core internal strategy type specialized for several ownership models:
- Generic `_Impl` stores a reference to the smart pointer, a temporary pointer slot, and deferred reset arguments in a tuple.
- Raw-pointer specializations either expose the underlying pointer directly or mediate pointer-type conversion.
- `unique_ptr` specializations directly expose the private stored pointer for efficiency and optionally update the deleter after the call.
- `shared_ptr` specializations prebuild a control block so post-call adoption can happen without throwing from the adaptor destructor.
- The destructor of the generic `_Impl` is the commit point. It computes the effective pointer type, then prefers `reset(ptr, args...)`, otherwise constructs a replacement smart pointer from the pointer and arguments.

## Control Flow
- `out_ptr_t` constructor stores references/arguments and, when supported by the chosen `_Impl`, calls `_M_out_init()` to clear the target before handing out a raw pointer.
- `inout_ptr_t` constructor similarly initializes `_Impl`, then calls `_M_inout_init()` to copy out the current raw pointer value when the adapted type supports `release()`.
- User code passes the adaptor object to a C API, which sees it via `operator _Pointer*()` or `operator void**()`.
- After the foreign call returns, adaptor destruction runs `_Impl` finalization:
- Generic smart pointers adopt the returned pointer through `reset` if available, or by assignment from a newly constructed smart pointer.
- Raw-pointer specializations write the possibly-converted pointer value back to the original lvalue.
- `unique_ptr` specializations often avoid extra temporary storage by exposing the internal pointer slot directly.
- `shared_ptr` uses a preallocated control block, then patches in the final pointee during destruction if one was produced.

## Dependencies
- `<tuple>` stores deferred reset/deleter/allocation arguments for final adoption.
- `<bits/ptr_traits.h>` contributes pointer-type utilities used in pointer deduction and conversion support.
- `<bits/version.h>` and `__glibcxx_out_ptr` gate the feature to supported C++23 configurations.
- The implementation also depends on internal smart-pointer traits such as `__is_shared_ptr`, `__shared_ptr`, and pointer-deduction helpers in the same header.

## Integration Points
- This header backs the public `<memory>` `out_ptr`/`inout_ptr` API surface.
- It is designed specifically for interop with C APIs that expose signatures like `int f(T**)` or `int f(void**)`.
- The `unique_ptr` and `shared_ptr` specializations rely on private libstdc++ representation details, so the implementation is tightly coupled to the library’s smart-pointer internals.

## Risks
- The primary commit happens in a destructor, which makes exception safety extremely sensitive. The `shared_ptr` path does extra constructor-time setup precisely to avoid destructor-time allocation failures.
- The code assumes exact knowledge of `unique_ptr` and `shared_ptr` private layout. Internal representation changes elsewhere in libstdc++ must update these specializations in lockstep.
- Type conversion through `void**` and converted raw-pointer specializations is inherently unsafe if the C API writes an incompatible pointer type.
- `inout_ptr_t` forbids `shared_ptr` because shared ownership cannot safely support the release/reacquire protocol used by the generic path.

## Test/Build Signals
- The file is enabled only under the C++23 feature macro `__glibcxx_out_ptr`.
- Coverage should include raw pointers, `unique_ptr` with default and replacement deleters, `shared_ptr` with custom deleter/allocator, null-return cases, pointer conversion through `void**`, and APIs that leave existing inout pointers unchanged or replace them.
- The static assertions in `out_ptr_t` and `inout_ptr_t` act as compile-time contract checks for unsupported `shared_ptr` usage patterns.
