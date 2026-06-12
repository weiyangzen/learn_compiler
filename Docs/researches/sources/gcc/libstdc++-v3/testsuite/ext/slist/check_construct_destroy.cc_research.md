# Research: sources/gcc/libstdc++-v3/testsuite/ext/slist/check_construct_destroy.cc

## Purpose
This runtime test measures element construction and destruction counts for several `slist` operations using a tracking allocator.

## Important APIs/Data Structures
It uses `__gnu_cxx::slist<int, tracker_allocator<int>>`, `tracker_allocator_counter::reset`, `check_construct_destroy`, range construction, `insert`, iterator advancement via `std::advance`, and a fixed test array.

## Control Flow
`main` repeatedly resets allocator counters, performs container operations inside scopes, and checks expected construction/destruction counts both during and after object lifetime. It covers empty construction, range construction, single-element insert, short-range insert, and long-range insert.

## Dependencies
The file depends on `<ext/slist>`, `<iterator>`, and `<testsuite_allocator.h>`.

## Integration Points
It exercises allocator-aware node management for the SGI `slist` extension and uses the generic testsuite allocation accounting helpers.

## Risks
The test focuses on object lifetime accounting, not ordering, iterator validity, or exception-safety behavior during insertion.

## Test/Build Signals
The program returns `0` only if all `check_construct_destroy` expectations hold, so it is a strict runtime behavioral test.
