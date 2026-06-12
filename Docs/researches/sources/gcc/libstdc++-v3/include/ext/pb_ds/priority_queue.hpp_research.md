# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/priority_queue.hpp

## Purpose
This header is the public PBDS priority-queue facade. It exposes `__gnu_pbds::priority_queue` as a policy-selected heap wrapper and delegates all real storage and algorithm work to an implementation chosen from the heap tag.

## Important APIs/data structures
- `template<typename _Tv, typename Cmp_Fn, typename Tag, typename _Alloc> class priority_queue`
- Type aliases mirror container traits: `value_type`, `cmp_fn`, `container_category`, `allocator_type`, size and difference types, pointer/reference aliases, and iterator families.
- The inheritance target is `detail::container_base_dispatch<_Tv, Cmp_Fn, _Alloc, Tag>::type`, which is the real heap implementation.

## Control flow
Construction is thin. Default and comparator constructors forward into the selected base. Range constructors call `base_type::copy_from_range(first_it, last_it)` after optional comparator initialization. Copy assignment uses copy-and-swap, so mutation flow is `copy -> swap -> destroy old state`.

## Dependencies
Direct dependencies are `tag_and_trait.hpp`, `detail/priority_queue_base_dispatch.hpp`, and `detail/standard_policies.hpp`, plus `<bits/c++config.h>`. The header assumes the dispatch layer provides iterators, point iterators, `swap`, and range-copy support.

## Integration points
The key integration point is the `Tag` template parameter. `pairing_heap_tag`, `binary_heap_tag`, `binomial_heap_tag`, `rc_binomial_heap_tag`, and `thin_heap_tag` all route to different base classes through compile-time dispatch. User code sees a uniform type while PBDS internals specialize behavior behind the base.

## Risks
The public class itself is low-risk, but semantics depend heavily on the selected base tag. Iterator stability, supported operations, asymptotics, and exception behavior are not defined here and can differ substantially across heap policies. Because the class inherits implementation directly, ABI and behavior are tightly coupled to the dispatch result.

## Test/build signals
This is a header-only front door with include guards and no out-of-line implementation except trivial inline members. Successful builds depend on the dispatch header supplying the full base API. The small surface suggests tests should focus on tag coverage, range construction, copy/swap assignment, and iterator type availability rather than logic inside this header.
