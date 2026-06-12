# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/layout_stride/extents.verify.cpp

Purpose: negative compile test for `std::layout_stride::mapping<Extents>` template mandates. It confirms that `Extents` must be an `std::extents` specialization and that fully static mappings must have representable span sizes.

Important APIs/data structures: `std::layout_stride::mapping`, `std::extents`, `std::numeric_limits`, and lit `expected-error` annotations. The test uses invalid template arguments and very large static extents to force mandate diagnostics.

Control flow: helper functions instantiate bad mappings. `not_extents()` attempts `mapping<int>`. `representable()` instantiates a mapping with static extents whose product cannot be represented by the mapping index type.

Dependencies: includes `<mdspan>` and relies on libc++ verify-test infrastructure that checks compiler diagnostics rather than executing `main`.

Integration points: protects mdspan layout policy validation in libc++. It complements runtime `layout_stride` mapping tests by checking errors that must occur at compile time.

Risks: diagnostic wording is implementation-sensitive, so changes to libc++ static assertion messages or compiler formatting can require test updates. It does not check dynamic overflow paths.

Test/build signals: unsupported before C++23. The expected outcome is compilation failure matching annotated diagnostics.
