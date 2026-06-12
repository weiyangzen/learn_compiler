# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/array.swap/swap.verify.cpp

## Purpose
This file is a libc++ negative compile-time diagnostic test for container test `swap.verify.cpp`. It focuses on swap behavior for `std::array` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<array>`; `void swap(array& a);`.

## Important APIs/Data Structures
- <array>
- void swap(array& a);
- expected-error-re@*:* {{static assertion failed{{.*}}cannot swap zero-sized array of type 'const T'}}
- Primary container under test: `std::array`.
- Local named helpers/types include `swap`.

## Control Flow
- This is a negative compile test: it intentionally forms invalid code and relies on verifier annotations instead of a successful runtime path.
- Local helpers/data types in play: `swap`, `test`.

## Dependencies
- Standard/library headers: `<array>`, `<cassert>`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::array` under `test/std/containers/sequences`.
- Runs through libc++ verify-test infrastructure where expected diagnostics are part of the pass condition.

## Risks
- Diagnostic wording and expected-error line placement are fragile when implementation constraints or compiler diagnostics change.

## Test/Build Signals
- Expected result: compilation fails with annotated diagnostics; verifier comments are the success oracle.
- Observed checks: 2 verifier expectation comments for diagnostics.
