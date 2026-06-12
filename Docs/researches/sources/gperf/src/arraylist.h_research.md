# Research: sources/gperf/src/arraylist.h

## Purpose
`arraylist.h` defines a minimal vector-like template used by gperf in place of the standard library. The goal is contiguous storage and inlineable operations without pulling in a larger C++ container implementation.

## Important APIs/Data Structures
`ArrayListRepresentation` stores raw backing state: `_item`, `_nitems`, `_nitems_max`, plus the private `ensure_capacity` helper.
`template <class T> class ArrayList` exposes the container interface: constructor, destructor, `size()`, `get_at()`, `set_at()`, and `add_last()`.
The destructor explicitly destroys elements in reverse order when `T` is not trivially destructible, then frees the storage with `free`.

## Control Flow
Most behavior is inline. Reads and writes perform optional bounds checks when optimization is disabled. `add_last` grows storage through `_rep.ensure_capacity`, placement-news a copy of the new element into the next slot, increments `_nitems`, and returns the insertion index. Destruction walks backward through initialized elements before freeing storage.

## Dependencies
The header includes `<stdlib.h>`, `<new>`, and `<type_traits>` for C++11-and-newer trivial-destructor detection. It relies on the out-of-line `ArrayListRepresentation::ensure_capacity` implementation in `arraylist.cc`.

## Integration Points
The type is intended as a local infrastructure container for gperf algorithm code, giving later translation units a compact appendable array abstraction without depending on `std::vector`.
The representation/helper split allows a single compiled `ensure_capacity` implementation to serve all instantiations.

## Risks
The file explicitly restricts `T` to types that can be freely moved in memory, because growth uses `realloc` rather than move constructors.
Manual memory management means exception-safety is limited to the small implemented paths.
Bounds checks disappear under optimization, so invalid indices become undefined behavior in release builds.

## Test/Build Signals
Debug/non-optimized builds abort on out-of-range access, which is a built-in misuse signal.
Repeated append/destruction cycles with representative element types are the practical validation path for this container.
