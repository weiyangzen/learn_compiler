# Research: sources/llvm-project/libcxx/test/std/containers/sequences/array/array.overview/nttp.verify.cpp

## Purpose
This file is a libc++ negative compile-time diagnostic test for non-type template parameter structural type and equivalence checks for `std::array`. It focuses on nttp behavior for `std::array` and checks that the implementation exposes the expected standard/library contract. The source comment identifies the relevant API surface as: `<array>`; `LWG-3382 NTTP for pair and array:`.

## Important APIs/Data Structures
- <array>
- LWG-3382 NTTP for pair and array:
- array<T, N> is a structural type ([temp.param]) if T is a structural type.
- expected-error-re@*:* {{non-type template parameter has non-literal type 'std::array<NotALiteral, 1U{{L{0,2}.*}}>'}}
- expected-error-re@*:* {{type {{.+}} of non-type template parameter is not a structural type}}
- expected-error@-1 {{non-type template parameter has non-literal type 'std::array<NotALiteral, 1>'}}
- expected-error-re@-1 {{type 'std::array<{{(std::)?}}string, 2>'{{( \(aka 'std::array<std::string, 2>'\))?}} of non-type template parameter is not a structural type}}
- expected-error-re@-1 {{type {{.+}} of non-type template parameter is not a structural type}}
- Primary container under test: `std::array`.
- Local named helpers/types include `LiteralBase`, `LiteralNSDM`, `LiteralType`, `NotALiteral`, `T`.

## Control Flow
- This is a negative compile test: it intentionally forms invalid code and relies on verifier annotations instead of a successful runtime path.
- Local helpers/data types in play: `LiteralBase`, `LiteralNSDM`, `LiteralType`, `NotALiteral`, `test`, `T`.

## Dependencies
- Standard/library headers: `<array>`, `<cstddef>`, `<string>`.

## Integration Points
- Part of libc++ standard conformance coverage for `std::array` under `test/std/containers/sequences`.
- Runs through libc++ verify-test infrastructure where expected diagnostics are part of the pass condition.

## Risks
- Diagnostic wording and expected-error line placement are fragile when implementation constraints or compiler diagnostics change.
- Lit feature gates restrict coverage to supported language modes/configurations; behavior outside those modes is intentionally not checked here.

## Test/Build Signals
- Expected result: compilation fails with annotated diagnostics; verifier comments are the success oracle.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Observed checks: 6 verifier expectation comments for diagnostics.
