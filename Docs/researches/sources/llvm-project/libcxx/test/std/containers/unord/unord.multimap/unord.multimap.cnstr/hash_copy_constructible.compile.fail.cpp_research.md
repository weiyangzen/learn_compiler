# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.multimap/unord.multimap.cnstr/hash_copy_constructible.compile.fail.cpp

## Purpose
Negative coverage proving std::unordered_multimap construction rejects a hasher that is not copy constructible where the standard requires a copyable hasher.

## Important APIs/Data Structures
Important APIs/data structures: `<unordered_map>`. The source defines or uses a non-copy-constructible hash functor in an unordered multimap constructor instantiation.

## Control Flow
Control flow: the translation unit attempts to instantiate the affected constructor. The expected result is compilation failure, so there is no runtime path.

## Dependencies
The file depends on <unordered_map>, C assert/type-trait support as used by the assertions, libc++ test macros, and local test utilities named by its includes: <unordered_map>.

## Integration Points
Integration points: This protects constructor mandates for the hasher stored inside the unordered container and catches accidental relaxation in libc++ internals.

## Risks
Risks: If the implementation delays or omits the copy-constructibility check, invalid containers may compile until a later, less clear template error or runtime path.

## Test/Build Signals
Test/build signals: This is a libc++ lit negative compile test. Relevant annotations are: UNSUPPORTED: c++03 Successful signals are compilation under the intended language modes and the build failing as expected for the non-copy-constructible hasher case.
