# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/construct_at.h

## Purpose
Provides libc++ internal object construction and destruction primitives used where C++20 `construct_at` semantics are needed in the C++03 header tree.

## Important APIs/Data Structures
`__construct_at`, scalar `__destroy_at`, range `__destroy`, and `__reverse_destroy` construct an object at an address and destroy objects or ranges.

## Control Flow
`__construct_at` asserts the destination pointer is non-null and uses placement new on `std::__voidify(*location)` with forwarded arguments. `__destroy_at` asserts non-null and invokes the scalar destructor. `__destroy` walks forward over a range and destroys each element by address; `__reverse_destroy` walks backward from the end.

## Dependencies
Depends on configuration, addressof/voidify-style placement helpers, iterator utilities, type traits for arrays and trivial destructibility, and forwarding.

## Integration Points
Allocator traits, uninitialized algorithms, containers, optional-like temporaries, and smart pointer control blocks use these primitives for centralized lifetime management.

## Risks
Lifetime primitives are easy to misuse: the pointer must designate suitably aligned storage for a live or to-be-live object. Destroy helpers must not destroy unconstructed storage or skip non-trivial destructors.

## Test/Build Signals
Build signals are successful construction of scalar, array, cv-qualified, and allocator-dispatched objects. Test signals include placement construction, exception propagation, destruction order, trivial-destruction elision, and interaction with fancy pointer address conversion.
