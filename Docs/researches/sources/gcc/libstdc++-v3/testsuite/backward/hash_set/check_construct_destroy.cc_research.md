# Research: sources/gcc/libstdc++-v3/testsuite/backward/hash_set/check_construct_destroy.cc

## Purpose
- Allocation-accounting regression for `hash_set` using the testsuite tracker allocator, verifying bucket and node construction/destruction balance under several scenarios.

## Important APIs/Data Structures
- Defines `Container` as `__gnu_cxx::hash_set<int, ..., tracker_allocator<int>>`.
- Uses `tracker_allocator_counter::reset()` and `check_construct_destroy(...)` from `testsuite_allocator.h`.

## Control Flow
- Repeats several scoped container scenarios: empty construction, range construction, single insert, short-range insert, and long-range insert.
- After each scope, compares tracked allocation/destruction counts against expected bucket-plus-element totals.
- Returns non-zero if any accounting check fails.

## Dependencies
- Headers: `<hash_set>`, `<functional>`, `<iterator>`, `<testsuite_allocator.h>`.
- Depends on testsuite allocator instrumentation rather than standard runtime assertions.

## Integration Points
- Connects legacy container behavior to the common libstdc++ allocator-test infrastructure.
- Useful for catching leaks or mismatched construction/destruction in backward container code.

## Risks
- Expected bucket counts may depend on implementation policy; substantial internal changes could require test updates.
- Focused on allocation accounting, not lookup or iterator semantics.

## Test/Build Signals
- Returns `0`/`1` based on allocator accounting instead of using `VERIFY`.
- `-Wno-deprecated` confirms this is deliberate backward-API coverage.
