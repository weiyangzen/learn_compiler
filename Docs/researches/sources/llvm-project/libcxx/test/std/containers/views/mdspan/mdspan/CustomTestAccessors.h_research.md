# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/CustomTestAccessors.h

Purpose: shared test header providing custom mdspan accessors and data handles with deliberately unusual construction, conversion, move, and access behavior. These types let constructor, conversion, assignment, move, and property tests exercise constraints that `std::default_accessor` cannot expose.

Important APIs/data structures: `no_default_ctor_handle`, `not_const_convertible_handle`, `move_counted_handle`, `checked_accessor<T>` specializations, `conv_test_accessor_nc`, `conv_test_accessor_c`, and `convertible_accessor_but_not_handle`. Accessors define standard mdspan nested types such as `element_type`, `reference`, `data_handle_type`, and `offset_policy`.

Control flow: the header has no `main`; behavior is encoded in constructors, conversion operators, `access`, `offset`, and static assertions. `move_counted_handle` increments a static counter on runtime move construction. `checked_accessor` specializations vary default constructibility, explicit conversions, handle const-convertibility, and reference types.

Dependencies: includes `<mdspan>`, `<cassert>`, `<cstddef>`, and `<type_traits>`.

Integration points: consumed by the mdspan tests in this directory to validate constraints for custom accessors and handles, including incompatible handle conversions and explicit accessor conversions.

Risks: because these are test scaffolds, changing one specialization can affect many unrelated-looking mdspan tests. Some behavior differs in constant evaluation because move counting is runtime-only.

Test/build signals: validated indirectly by all including tests and by static assertions embedded in the header.
