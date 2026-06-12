# Research: sources/gcc/libstdc++-v3/include/bits/uses_allocator.h

## Purpose
This header implements libstdc++’s core uses-allocator trait and construction dispatch machinery. It answers two questions for library internals: whether a type participates in allocator-aware construction, and if so, whether the allocator must be passed in leading `allocator_arg_t` form or trailing allocator form.

## Important APIs/Data Structures
The central public pieces are `allocator_arg_t`, the inline constant `allocator_arg`, and `uses_allocator<_Tp, _Alloc>`. Internally, `__erased_type` and `__is_erased_or_convertible` support the Library Fundamentals type-erased allocator protocol in addition to normal allocator convertibility.

Construction dispatch is encoded in the tiny marker hierarchy:

- `__uses_alloc0` means do not pass an allocator.
- `__uses_alloc1<_Alloc>` means construct as `T(allocator_arg, alloc, args...)`.
- `__uses_alloc2<_Alloc>` means construct as `T(args..., alloc)`.

`__uses_alloc_t` computes the proper marker type from `uses_allocator` and constructor viability. Trait helpers such as `__is_uses_allocator_constructible`, `__is_nothrow_uses_allocator_constructible`, and `__allocator_for` are used elsewhere in allocator-aware containers and utilities.

## Control Flow
The control path is:

1. `uses_allocator` checks for a nested `allocator_type`.
2. If present, it tests whether `_Alloc` is convertible to that type or the nested type is `__erased_type`.
3. `__uses_alloc<true, ...>` then prefers the leading `allocator_arg_t` constructor form when available; otherwise it chooses the trailing allocator form.
4. A `static_assert` forces the invariant that allocator-aware types must be constructible in at least one of those two forms.
5. `__uses_allocator_construct` obtains the marker from `__use_alloc` and calls the matching `__uses_allocator_construct_impl`, which performs placement new with the chosen argument layout.

Passing an rvalue allocator to `__use_alloc` is deleted, which prevents storing the address of a temporary allocator inside the marker object.

## Dependencies
The file depends on `<type_traits>` and `bits/move.h`. It also expects basic libstdc++ trait building blocks such as `__or_`, `__void_t`, and `__addressof`.

## Integration Points
This header is foundational for allocator-aware construction across the library. `scoped_allocator_adaptor`, pair/tuple-like emplacement machinery, containers constructing elements in uninitialized storage, and later C++20 allocator helpers all rely on the conventions defined here.

It also feeds directly into `bits/uses_allocator_args.h`, which builds higher-level tuple-based argument preparation on top of the same detection rules.

## Risks
The header is small but correctness-sensitive. Constructor-selection bugs here propagate widely into containers and tuple/pair emplacement paths. The deleted rvalue overload protects one lifetime hazard; removing or bypassing it would create dangling allocator pointers in dispatch objects.

Another risk is that `uses_allocator == true` is not enough by itself. The file assumes the type actually supports one of the sanctioned constructor shapes and fails hard with `static_assert` otherwise.

## Test/Build Signals
Build signals are primarily trait and overload-resolution based:

- `uses_allocator_v` appears only in C++17 and later.
- `__allocator_for` appears only when concepts are available.
- Successful builds require allocator-aware construction tests for prefix and suffix forms, erased allocator types, and `noexcept` propagation through `__is_nothrow_uses_allocator_constructible`.

Failures normally surface as template instantiation errors in allocator-using containers rather than in this header directly.
