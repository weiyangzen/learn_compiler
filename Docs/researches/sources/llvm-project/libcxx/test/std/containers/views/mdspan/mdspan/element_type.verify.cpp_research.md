# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/element_type.verify.cpp

Purpose: negative compile test for mdspan `ElementType` mandates. It ensures `ElementType` is complete, object, non-abstract, non-array, and matches the accessor's `element_type`.

Important APIs/data structures: `std::mdspan`, `std::dextents`, `std::extents`, `std::default_accessor`, and custom invalid accessors `VoidAccessor`, `RefAccessor`, and `FuncAccessor`.

Control flow: individual functions instantiate invalid mdspan specializations for incomplete, void, reference, function, abstract class, array, and accessor-mismatch element types. Each instantiation is annotated with expected diagnostics.

Dependencies: includes `<mdspan>` and uses libc++ verify-test diagnostic checking.

Integration points: protects front-door template validation for mdspan and prevents nonsensical element/accessor combinations from reaching deeper implementation code.

Risks: diagnostic text is implementation-sensitive. The test only validates rejected instantiations; valid element cases are covered by pass tests elsewhere.

Test/build signals: unsupported before C++23. Success is expected compilation failure with matching `expected-error` annotations.
