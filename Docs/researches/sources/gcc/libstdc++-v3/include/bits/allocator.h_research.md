# Research: sources/gcc/libstdc++-v3/include/bits/allocator.h

## Purpose
This header defines libstdc++'s `std::allocator` interface layer, including the historical `allocator<void>` specialization kept for ABI stability and the primary `allocator<_Tp>` template used by default allocator-aware code.

## Important APIs/data structures
- `template<> class allocator<void>`
  - Preserves legacy ABI properties while exposing the members expected by newer standards.
  - Defines `value_type`, `size_type`, `difference_type`, propagation traits, and in C++20 keeps trivial constructors/destructor plus cross-type converting constructor.
  - Allocation members are intentionally absent in newer modes, matching the comment that such operations are ill-formed.
- `template<typename _Tp> class allocator : public __allocator_base<_Tp>`
  - Public type aliases for value, size, difference, and in pre-C++20 modes raw pointer/reference aliases and `rebind`.
  - Constructors and destructor are `constexpr`/always-inline where supported.
  - C++20 constexpr dynamic-allocation path provides `allocate(size_t)` and `deallocate(_Tp*, size_t)`.
  - Optional C++23 path provides `allocate_at_least(size_t)`.
  - Equality operators always report all allocators of the same type as equal.
- `template<typename _Tp> class allocator<const _Tp>`, `allocator<volatile _Tp>`, and `allocator<const volatile _Tp>`
  - Compatibility specializations marked undocumented near the end of the file.
- `extern template class allocator<char>;` and `allocator<wchar_t>;`
  - Explicit-instantiation suppression hooks when `_GLIBCXX_EXTERN_TEMPLATE` is enabled.

## Control flow
- Most runtime behavior is thin forwarding into `__allocator_base<_Tp>`.
- `allocate(size_t)` has a constant-evaluation branch:
  - In constant evaluation it performs overflow checking and uses global `::operator new`.
  - Otherwise it forwards to `__allocator_base<_Tp>::allocate`.
- `allocate_at_least(size_t)` uses `if consteval` and a compile-time `requires` check to either call the base-class `allocate_at_least` or fall back to `{ allocate(n), n }`.
- `deallocate` similarly distinguishes constant evaluation from normal runtime deallocation.
- Equality/inequality operations are trivial and unconditional.

## Dependencies
- `<bits/c++allocator.h>` provides the implementation base class macro-bound to `__allocator_base`.
- `<bits/memoryfwd.h>` supplies forward declarations used by memory facilities.
- `<type_traits>` is included in C++11 and later for trait types and propagation markers.

## Integration points
- `alloc_traits.h` specializes `allocator_traits<allocator<_Tp>>` and `allocator_traits<allocator<void>>` around this header's surface.
- Any standard container using the default allocator ultimately depends on this type or its base-class forwarding behavior.
- The constant-evaluation allocation hooks integrate with modern constexpr allocation support rather than only runtime heap allocation.

## Risks
- The file explicitly carries ABI compatibility constraints around `allocator<void>`; changes here can affect cross-dialect compatibility.
- The behavior split between older standards, C++20 constexpr allocation, and optional C++23 `allocate_at_least` increases mode-dependent API shape.
- Specialized compatibility forms for cv-qualified allocators and extern-template suppression make the type surface broader than the primary standard allocator model.

## Test/build signals
- Strong standard-version gating: `__cplusplus`, `__cpp_constexpr_dynamic_alloc`, `__glibcxx_allocate_at_least`, and `_GLIBCXX_EXTERN_TEMPLATE`.
- Inline and constexpr annotations indicate performance and constant-evaluation expectations.
- Overflow protection in constexpr `allocate` is a key correctness signal.
- No direct tests are embedded; downstream compilation of `<memory>` and allocator-aware containers is the practical verification path.
