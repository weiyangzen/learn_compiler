# Research: sources/gperf/src/arraylist.cc

## Purpose
`arraylist.cc` supplies the out-of-line storage-growth helper for the lightweight `ArrayList` template used by gperf internals. The rest of the container is intentionally inline in the header.

## Important APIs/Data Structures
The only implemented routine is `ArrayListRepresentation::ensure_capacity(size_t n, size_t size_of_T)`.
The relevant data members live in `ArrayListRepresentation`: `_item`, `_nitems`, and `_nitems_max`.

## Control Flow
`ensure_capacity` computes a geometric growth target (`2 * _nitems_max + 1`), raises it to `n` when necessary, reallocates the raw buffer to `new_max * size_of_T`, throws `std::bad_alloc` on failure, and updates `_item` and `_nitems_max`. Existing elements are treated as moved by `realloc`, so the old storage is considered uninitialized after success.

## Dependencies
The file includes `config.h`, the local `arraylist.h` specification, and `<new>` for `std::bad_alloc`. It uses C allocation via `realloc`.

## Integration Points
Every `ArrayList<T>::add_last` call in the header eventually funnels capacity growth through this function.
The split between inline template logic and one out-of-line representation helper keeps generated code size down across translation units.

## Risks
The container assumes elements are safely movable by raw `realloc`, which is stricter than general C++ object semantics and is called out in the header comments.
Overflow on `new_max * size_of_T` is not checked explicitly.
Reallocation failure is surfaced as an exception, so callers compiled with different exception expectations need to tolerate `std::bad_alloc`.

## Test/Build Signals
Successful growth under repeated `add_last` operations is the direct behavioral signal.
Correct interaction with nontrivially destructible but trivially movable element types is an implicit integration requirement from the paired header.
