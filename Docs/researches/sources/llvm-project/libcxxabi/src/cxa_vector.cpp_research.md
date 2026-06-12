# Research: sources/llvm-project/libcxxabi/src/cxa_vector.cpp

## Purpose

`cxa_vector.cpp` implements the Itanium C++ ABI array construction and destruction APIs. These helpers support compiler-generated code for `new[]`, `delete[]`, array construction, array copy construction, cleanup during partial construction, and cookie-based element-count tracking.

The file focuses on correct exception safety: if construction fails, already-constructed elements are destroyed and allocated storage is released; if destructors throw in forbidden situations, the process terminates.

## Important APIs/Data Structures

- `__get_element_count` and `__set_element_count`: read and write the array cookie stored immediately before the first element.
- `st_heap_block2` and `st_heap_block3`: RAII wrappers for deallocation functions taking either `(void*)` or `(void*, size_t)`.
- `st_cxa_cleanup`: RAII cleanup that calls `__cxa_vec_cleanup` for the number of elements constructed so far.
- `st_terminate`: terminates if active at scope exit, used to enforce destructor exception rules.
- `throw_bad_array_new_length`, `mul_overflow`, `add_overflow`, and `calculate_allocation_size_or_throw`: detect array allocation size overflow and throw `std::bad_array_new_length` or abort in no-exceptions builds.
- `__cxa_vec_new`, `__cxa_vec_new2`, `__cxa_vec_new3`: allocate and construct arrays.
- `__cxa_vec_cctor`: copy-construct one array from another with cleanup on partial failure.
- `__cxa_vec_ctor`: construct each element in an array.
- `__cxa_vec_dtor`: destroy elements in reverse order, attempting remaining destruction if one destructor throws.
- `__cxa_vec_cleanup`: destroy elements during cleanup and terminate if a destructor escapes.
- `__cxa_vec_delete`, `__cxa_vec_delete2`, `__cxa_vec_delete3`: destroy cookie-tracked arrays and deallocate storage.

## Control Flow

Array allocation begins by computing `element_count * element_size + padding_size` with overflow checks. `__cxa_vec_new2` and `__cxa_vec_new3` allocate the heap block, advance the returned array pointer past cookie padding when present, store the element count in the cookie, and call `__cxa_vec_ctor`. The scoped heap wrapper releases ownership only after construction succeeds.

`__cxa_vec_ctor` loops forward through the array and calls the constructor if non-null. `st_cxa_cleanup` tracks the current index so an exception destroys only the completed prefix.

`__cxa_vec_cctor` uses the same cleanup pattern while advancing source and destination pointers together.

`__cxa_vec_dtor` destroys elements in reverse order. It installs `st_terminate` when an exception is already uncaught so a second exception during stack unwinding terminates. Its cleanup guard preserves the requirement to destroy remaining elements if one destructor throws.

`__cxa_vec_cleanup` is stricter: it always terminates if any destructor exits through the function.

Delete helpers compute the original heap block by subtracting `padding_size`, wrap the deallocator immediately, and then call `__cxa_vec_dtor` when a cookie and destructor are present. The RAII heap wrapper ensures deallocation even if element destruction throws.

## Dependencies

- `cxxabi.h` declares the exported ABI functions.
- `__cxxabi_config.h` provides visibility, noreturn, and compiler feature macros.
- `<exception>` provides `std::terminate`.
- `<new>` provides `std::bad_array_new_length`.
- `abort_message.h` provides `__abort_message` in no-exceptions builds.
- `__cxa_uncaught_exception` is used to decide destructor exception behavior during array destruction.
- Compiler builtins `__builtin_mul_overflow` and `__builtin_add_overflow` are used when available.

## Integration Points

These symbols are called by compiler-generated code for C++ array new/delete expressions and aggregate array construction paths. The cookie layout must match the compiler's ABI assumptions: when `padding_size` is non-zero, the element count is stored in the `size_t` slot immediately before the returned array address.

The functions accept allocator/deallocator callbacks, letting generated code select default `operator new[]`, sized deallocation, or custom ABI paths. They also interact with the exception subsystem through cleanup behavior, `std::bad_array_new_length`, `std::terminate`, and `__cxa_uncaught_exception`.

## Risks

- Cookie layout is pointer-arithmetic-sensitive; mismatched `padding_size` corrupts the element count or deallocation address.
- `__cxa_vec_delete3` computes `element_size * element_count + padding_size` without the explicit overflow helper used by allocation, relying on the original valid allocation shape.
- Null constructor/destructor pointers intentionally skip work, but ABI callers must respect the rule that a zero padding size implies no cookie-derived destructor count.
- Destructor exception handling is subtle: `__cxa_vec_dtor` may rethrow after remaining cleanup, while `__cxa_vec_cleanup` terminates on any escaping destructor.
- No-exceptions builds abort instead of throwing `std::bad_array_new_length`.

## Test/Build Signals

Useful tests include successful construction and destruction order, partial construction failure cleanup, copy-construction failure cleanup, null constructor/destructor paths, zero padding paths, cookie count correctness, sized and unsized deallocation callbacks, and allocation-size overflow producing `std::bad_array_new_length`.

Exception tests should verify reverse destruction order, deallocation after destructor throw, termination on a second destructor exception, and termination from `__cxa_vec_cleanup` when a destructor throws.

Build signals include compiler support for overflow builtins and no-exceptions configurations that use the abort path.
