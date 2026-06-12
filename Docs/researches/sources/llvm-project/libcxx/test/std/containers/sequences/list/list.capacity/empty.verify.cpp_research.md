# Research: sources/llvm-project/libcxx/test/std/containers/sequences/list/list.capacity/empty.verify.cpp

## Purpose
This negative compile-time verification test covers `std::list::empty`. It is scoped to calling `empty()` before insertion, after insertion, and after clearing the list and records expected libc++ behavior for the corresponding standard container API.

## Important APIs/Data Structures
The central API surface is `std::list` around `std::list::empty`. Important supporting data structures are plain element values, iterators, and standard allocator types. The test also uses standard iterator positions, allocator instances, initializer lists, or range objects as required by the operation under test.

## Control Flow
The file intentionally forms an invalid or discouraged use of `std::list::empty`. Lit-style `expected-*` comments mark the diagnostic that must be emitted, so successful execution means compilation fails in the expected way rather than producing a runnable binary.

## Dependencies
It includes standard headers `<list>`. The file relies on the libc++ test harness conventions visible in the source, including assertions, `TEST_STD_VER` branches, lit annotations, and helper types when included.

## Integration Points
The file integrates with the libc++ standard library conformance suite under `test/std/containers/sequences`. Lit treats it as a verify test, and its path maps directly to the standard subclause for `std::list::empty`. Local helpers provide portable iterator, allocator, comparison, and assertion behavior across supported language modes.

## Risks
`std::list` operations must preserve node links, size bookkeeping, iterator validity rules, and allocator semantics. The observable `noexcept` specification depends on allocator traits, so small implementation changes can become ABI or conformance regressions. Negative tests are sensitive to diagnostic wording and standard-mode availability; comments must stay aligned with compiler output.

## Test/Build Signals
Build success is an expected diagnostic match: the compiler must reject or warn at the annotated expression and lit must consume the `expected-*` comments. Observed validation mechanisms include expected compiler warnings. Test annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
