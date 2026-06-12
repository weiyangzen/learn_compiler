# Research: sources/gcc/libstdc++-v3/include/bits/allocated_ptr.h

## Purpose
This header supplies internal RAII wrappers for allocator-returned storage. It packages the recurring pattern of allocate, maybe-construct, release on success, and deallocate on failure into small helper types used by memory-management code.

## Important APIs/data structures
- `template<typename _Alloc> struct __allocated_ptr`
  - Owns a single allocator pointer.
  - Stores `_Alloc* _M_alloc` and `pointer _M_ptr`.
  - Destructor deallocates one object if ownership was not released.
  - Offers `get()`, `release()`, `operator bool()`, and move construction.
- `__allocate_guarded(_Alloc&)`
  - Allocates space for one object and returns `__allocated_ptr`.
- `template<typename _Alloc> struct __allocated_obj : __allocated_ptr<_Alloc>`
  - Constructs a default-initialized `value_type` in the allocated storage.
  - Destructor invokes the object destructor before base-class deallocation.
  - Adds `operator*` and `operator->`.
- `__allocate_guarded_obj(_Alloc&)`
  - Convenience wrapper allocating and constructing one object.
- `template<typename _Alloc> struct _Scoped_allocation`
  - More general RAII memory owner for `n` objects.
  - Supports allocation-only construction and, when optional support macros are enabled, an `in_place_t` constructor that also constructs a single object.
  - `release()` hands the pointer to the caller; destructor only deallocates memory.

## Control flow
- `__allocated_ptr` has straightforward ownership flow:
  - Acquire pointer in constructor.
  - On move, transfer pointer and null out the source.
  - On destruction, call `allocator_traits<_Alloc>::deallocate` if `_M_ptr` is non-null.
- `__allocated_obj` layers object lifetime on top of storage lifetime:
  - Constructor placement-news a `value_type` into the storage returned by `__allocated_ptr`.
  - Destructor only destroys the object if ownership is still active.
- `_Scoped_allocation` allocates in its constructor and deallocates in the destructor unless `release()` has transferred ownership.
- The `in_place_t` constructor performs allocation first and then calls `allocator_traits<_Alloc>::construct`, with comments explicitly warning that the destructor will not destroy the constructed object if later user code throws before `release()`.

## Dependencies
- `<type_traits>` for constraints and type utilities.
- `<bits/ptr_traits.h>` for `pointer_traits` and address conversion.
- `<bits/alloc_traits.h>` for `allocator_traits`.
- `<bits/utility.h>` for helpers such as `std::__exchange`, `std::in_place_t`, and address utilities.

## Integration points
- Intended for internal use by allocator-aware code paths that need strong exception safety around allocation and construction.
- Integrates directly with `allocator_traits` rather than assuming raw pointers or `std::allocator`.
- `pointer_traits<pointer>::pointer_to` and `std::__to_address` let it work with fancy pointers as long as the allocator traits support them.

## Risks
- `_Scoped_allocation` intentionally separates memory deallocation from object destruction; the file comments call out an unsafe pattern where an object can be constructed and then leaked logically if later code throws before ownership transfer.
- `__allocated_obj` default-initializes `value_type` with placement new and does not provide a forwarding constructor here, so it is specialized for a narrow lifecycle pattern.
- The conversion constructor for `__allocated_ptr` is constrained to raw `value_type*`, which means some fancy-pointer acquisition paths must go through other constructors or utilities.

## Test/build signals
- C++11 is required; pre-C++11 includes only a compatibility warning header.
- Optional behavior is gated by `__glibcxx_optional` and `__cpp_deduction_guides`.
- Correctness signals are mostly RAII-based: nulling on move, `release()` transfer, and destructor cleanup.
- No test code is present in the header; exception-safety and fancy-pointer support are the main behaviors that downstream builds exercise.
