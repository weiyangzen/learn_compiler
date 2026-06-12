# Research: sources/gcc/libstdc++-v3/include/bits/new_allocator.h

## Purpose
`bits/new_allocator.h` implements `std::__new_allocator`, the canonical allocator backend that uses global `operator new` and `operator delete`. It is the base implementation behind `std::allocator` and the `__gnu_cxx::new_allocator` extension.

## Important APIs/Data Structures
- `template<typename _Tp> class __new_allocator`.
- Type aliases, `rebind`, and `propagate_on_container_move_assignment`.
- `allocate`, `deallocate`, `max_size`, `construct`, `destroy`, and C++23 `allocate_at_least`.
- Internal `_S_check_allocation_limit` and `_S_max_size` helpers.
- Equality operators that always report allocators as equal regardless of `T`.

## Control Flow
- `allocate` performs compile-time completeness checks for `_Tp`, then runtime size validation via `_S_check_allocation_limit`.
- Allocation chooses aligned or unaligned global `operator new` depending on `alignof(_Tp)` and aligned-new support.
- `allocate_at_least` optionally rounds the requested byte count up to the default allocation alignment and returns the extra object capacity when that can be done safely.
- `deallocate` selects sized and/or aligned delete forms based on feature macros and type alignment.
- `construct` forwards constructor arguments into placement new; `destroy` calls the destructor directly.

## Dependencies
- `<new>` for allocation primitives and `align_val_t`.
- `bits/new_throw.h` for overflow/allocation failure helpers.
- `bits/move.h` for forwarding and move support.
- `bits/memoryfwd.h` for allocator forward declarations and `allocation_result`.
- `type_traits` in C++11 and later.

## Integration Points
- Serves as the default low-level allocator path for standard containers through `std::allocator`.
- Pairs closely with `allocator_traits`, which adapts its API surface to container requirements.
- Overflow handling feeds into `bad_alloc` and `bad_array_new_length` infrastructure via `new_throw.h`.

## Risks
- Allocation-size math and the `allocate_at_least` rounding path are subtle overflow-sensitive code.
- Feature-gated aligned and sized deallocation behavior must stay matched with compiler/runtime support.
- This class is tiny but central; allocator regressions propagate into virtually every container and string implementation.

## Test/Build Signals
- Critical tests include oversized allocation rejection, aligned type allocation/deallocation, `allocate_at_least` count behavior, and construct/destroy forwarding.
- Incomplete-type allocation should fail at compile time in the supported standard modes.
- Because the implementation is header-only, regressions surface quickly in broad container build and runtime suites.
