# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/shared_ptr.h

## Purpose
Implements `std::shared_ptr`, `std::weak_ptr`, `enable_shared_from_this`, control blocks, refcount operations, and associated factory/cast utilities for the C++03 header tree.

## Important APIs/Data Structures
Key APIs include `bad_weak_ptr`, `__shared_count`, `__shared_weak_count`, pointer/control-block holders, deleter/allocator control blocks, `shared_ptr`, `weak_ptr`, `enable_shared_from_this`, `make_shared`, `allocate_shared`, pointer casts, owner comparisons, hashing, and stream insertion.

## Control Flow
A `shared_ptr` stores an observed pointer and a control block. Copying increments the shared count; destruction decrements it and invokes the managed deleter at zero shared owners, then releases weak ownership. `weak_ptr::lock` attempts to promote through the weak control block. Factory helpers allocate combined control block/object storage and use guards to clean up if construction fails.

## Dependencies
Depends on exception support, functional helpers, ostream forward declarations, addressof, allocation guards, allocators/traits/destructors, auto/unique pointer interop, compressed pairs, construction and uninitialized algorithms, many type traits, move/forward/swap utilities, verbose abort, `cstddef`, `<new>`, typeinfo, and atomics when available.

## Integration Points
Provides the shared ownership implementation used by `<memory>` and many library facilities that expose shared ownership, weak ownership, or `enable_shared_from_this` behavior.

## Risks
Reference counting must be atomic when threads are enabled and must use the correct memory ordering. Control block lifetime, custom deleters, allocator rebound storage, aliasing constructors, array support, and `enable_shared_from_this` hookup all have broad behavioral and ABI risk.

## Test/Build Signals
Build signals are successful instantiation across scalar, array, deleter, allocator, and no-exception configurations. Test signals include copy/move counts, destruction timing, weak promotion, bad weak construction, custom deleters, allocate/make shared exception cleanup, aliasing, casts, owner ordering, array deletion, and multithreaded refcount stress.
