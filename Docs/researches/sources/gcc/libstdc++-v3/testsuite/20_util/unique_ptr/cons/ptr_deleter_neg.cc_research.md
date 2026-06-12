# Research: sources/gcc/libstdc++-v3/testsuite/20_util/unique_ptr/cons/ptr_deleter_neg.cc

## Purpose
This compile-time negative test checks that the library rejects invalid code involving a `std::unique_ptr` constructor rule.

## Important APIs/Data Structures
Primary headers: `<memory>`. The file is mostly declarative and relies on standard-library templates directly, without much local scaffolding. Notable standard types used here: `std::unique_ptr`.

## Control Flow
The file has no runtime control path; translation succeeds or fails based on template instantiation alone. The test relies on successful declaration, overload resolution, or explicit instantiation rather than a deep runtime sequence. Expected diagnostics are part of the intended control flow: the test passes only if the compiler rejects marked constructs.

## Dependencies
The source depends on `<memory>`. It is gated for c++11.

## Integration Points
It integrates `unique_ptr` semantics with deleter traits, pointer aliases, array specializations, and comparison/hash/customization points exposed by `<memory>`.

## Risks
Negative tests are brittle around wording and SFINAE details; implementation refactors can change diagnostics without changing intent.

## Test/Build Signals
The testsuite directive is `compile` in c++11 mode. A pass means the translation unit compiles cleanly with the selected language mode. The file contains expected-error annotations, so successful failure is the intended signal.
