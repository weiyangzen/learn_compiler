# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.cons/iterator_sentinel.verify.cpp

Purpose: negative compile test for the iterator/sentinel span constructor, focused on explicitness and rejected null braced initialization.

Important APIs/data structures: `std::span`, template helper attempting implicit construction, and `expected-error` annotations.

Control flow: the helper tries copy-list-initialization of fixed-extent spans from iterator/sentinel arguments, expecting the explicit constructor diagnostic. Additional statements attempt `{0, 0}` initialization for several span types and expect no matching constructor.

Dependencies: includes `<span>` and minimal standard headers needed by the source.

Integration points: prevents overload-resolution regressions that would make fixed-extent endpoint construction implicitly usable or allow ambiguous integer null forms.

Risks: diagnostic text sensitivity is the main risk. Positive behavior is covered in `iterator_sentinel.pass.cpp`.

Test/build signals: unsupported before C++20. The file should fail compilation in exactly the annotated places.
