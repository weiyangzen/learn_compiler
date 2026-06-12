# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.cons/span.verify.cpp

Purpose: negative compile test for span construction from another span. It checks explicitness for fixed extents and rejection of incompatible cv conversions.

Important APIs/data structures: `std::span`, helper template `createImplicitSpan`, cv-qualified span specializations, and `expected-error` annotations.

Control flow: `createImplicitSpan` attempts copy-list-initialization into a fixed-extent span, expecting the constructor to be explicit. `checkCV` then attempts invalid conversions such as const-to-mutable and volatile-incompatible span construction, each annotated with expected errors.

Dependencies: includes `<span>`, `<cassert>` or standard headers used in source, `<string>`, and `test_macros.h`.

Integration points: complements positive span conversion tests by ensuring unsafe or unintended conversions remain ill-formed.

Risks: diagnostic wording is compiler-sensitive. Positive metadata preservation is handled in `span.pass.cpp`.

Test/build signals: unsupported before C++20. The verify harness expects compilation failure at annotated lines.
