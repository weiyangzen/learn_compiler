# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/unique_lock/requirements/explicit_instantiation.cc

## Purpose
- Compile-only conformance check that `std::unique_lock<std::mutex>` can be explicitly instantiated with no auxiliary includes beyond `<mutex>`.

## Important APIs/Data Structures
- Explicit template instantiation of `std::unique_lock<std::mutex>` inside namespace `std`.
- The file intentionally has no helper functions; the instantiation declaration is the test payload.

## Control Flow
- No runtime path.
- The compiler parses `<mutex>`, finds the complete template definition, and instantiates the specialization.

## Dependencies
- Sole library dependency is `<mutex>`.
- dg requirements demand C++11 and gthreads-enabled configuration.

## Integration Points
- Guards ABI and declaration completeness for `unique_lock` in minimal-include builds.
- Serves the `requirements` subsection of the `30_threads/unique_lock` tests.

## Risks
- Only checks that explicit instantiation compiles; it does not verify emitted symbols or runtime locking behavior.
- Success can still hide ODR or linkage problems in other translation units.

## Test/Build Signals
- `dg-do compile { target c++11 }` marks this as a compile-only gate.
- Comment `NB: This file is for testing with NO OTHER INCLUDES.` is an explicit signal that header self-sufficiency is the main contract.
