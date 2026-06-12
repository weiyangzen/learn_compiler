# Research: sources/llvm-project/libcxx/include/__vector/vector.h

## Purpose
Implements the primary `std::vector<T, Allocator>` container for non-bool element types.

## Important APIs/Data Structures
The class exposes standard vector member types, iterators, constructors, destructor, assignment, allocator access, element access, capacity management, modifiers, and internal helpers such as `__vallocate`, `__split_buffer` growth paths, annotation hooks, relocation traits, and exception-safety guards.

## Control Flow
The vector stores begin/end/capacity pointers plus allocator state. Constructors allocate and construct elements from counts, ranges, initializer lists, or containers. Growth paths allocate a split buffer, construct or relocate elements, then swap buffers under exception guards. Modifiers shift, insert, erase, destroy, and annotate memory as size/capacity changes.

## Dependencies
This header depends on many algorithms, allocator traits, iterator wrappers, memory construction/destruction utilities, range concepts, type traits, pointer-range checks, exception guards, move/forward/swap, and sanitizer annotations.

## Integration Points
It is the core implementation behind public `<vector>`, non-member erase/comparison/swap helpers, PMR aliases, and container trait specializations. It also integrates with debug bounded iterators and AddressSanitizer container annotations.

## Risks
Major risks are allocator propagation mistakes, invalid iterator/pointer handling during reallocation, exception-safety regressions during partial construction, overflow in capacity calculations, and sanitizer annotation mismatches. Range constructors and C++23 range overloads add overload-resolution complexity.

## Test/Build Signals
Signals include the full libc++ vector test suite: constructors, allocator behavior, iterator validity, capacity growth, insert/erase, exception safety with throwing elements/allocators, constexpr coverage, ranges overloads, ASan annotations, and ABI/trivial-relocation checks.
