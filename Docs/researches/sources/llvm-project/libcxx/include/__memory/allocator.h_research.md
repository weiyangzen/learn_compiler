# Research: sources/llvm-project/libcxx/include/__memory/allocator.h

## Purpose
Defines `std::allocator`, libc++'s default allocator for object storage.

## Important APIs/Data Structures
`allocator<T>` provides `value_type`, size/difference types, propagation traits, `allocate`, `deallocate`, C++23 `allocate_at_least`, equality, and deprecated pre-C++20 members. There is also a pre-C++20-era `allocator<void>` specialization.

## Control Flow
`allocate` checks `max_size`, throws bad array length on overflow, uses plain `operator new` during constant evaluation, and otherwise calls libc++ allocation helpers. `deallocate` mirrors that constant-evaluation split.

## Dependencies
Depends on allocator traits, low-level new/delete allocation helpers, type traits rejecting const/volatile value types, and forwarding utilities.

## Integration Points
Special-cased by `allocator_traits` and used as the default allocator throughout standard containers.

## Risks
ABI toggles around trivial default construction and removed members affect compatibility. Allocation size checks must prevent overflow for incomplete or huge types.

## Test/Build Signals
Cover allocation/deallocation, constexpr allocation, removed/deprecated member availability by standard mode, const/volatile rejection, equality, and `allocate_at_least`.
