# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/allocator.h

## Purpose
Implements the C++03 header-tree version of `std::allocator`, including removed legacy member typedefs and member functions kept for compatibility.

## Important APIs/Data Structures
`allocator<T>`, `allocator<void>`, optional `allocator<const void>`, `__non_trivial_if`, `allocate`, `deallocate`, `construct`, `destroy`, `max_size`, `address`, `rebind`, and equality operators are the key contracts.

## Control Flow
`allocate` rejects counts beyond `allocator_traits<allocator>::max_size`, uses plain `::operator new` during constant evaluation, and otherwise calls `std::__libcpp_allocate` with size and alignment. `deallocate` mirrors this with `::operator delete` or `std::__libcpp_deallocate`. Construction uses placement new and destruction calls the element destructor.

## Dependencies
Depends on address helpers, allocation result support, allocator traits, const/volatile/void/type evaluation traits, forwarding, `cstddef`, and `<new>`.

## Integration Points
Serves as the default allocator for libc++ containers and as the baseline specialization recognized by allocator traits and uninitialized algorithm optimizations.

## Risks
ABI compatibility drives details such as `__non_trivial_if` and `allocator<void>` handling. Incorrect constant-evaluation branching, alignment forwarding, or max-size checks would break containers broadly.

## Test/Build Signals
Build signals are successful container instantiation in C++03 mode. Test signals include allocation/deallocation pairing, max-size overflow, construct/destroy calls, `allocator<void>` rebinding, equality semantics, constexpr allocation paths where enabled, and ABI/layout compatibility checks.
