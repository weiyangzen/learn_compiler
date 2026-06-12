# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/conversion.verify.cpp

Purpose: negative compile test for mdspan converting constructor mandates that cannot be expressed as ordinary `static_assert(!is_constructible_v<...>)` checks. It targets incompatible data handles and incompatible extents despite otherwise-convertible mappings.

Important APIs/data structures: `std::mdspan`, `std::extents`, `std::layout_right`, `convertible_accessor_but_not_handle`, `not_const_convertible_handle`, and `always_convertible_layout`.

Control flow: `cant_construct_data_handle_type()` builds a non-const mdspan with a custom accessor and then attempts conversion to a const mdspan whose accessor is convertible but whose handle is not. `mapping_constructible_despite_extents_compatibility()` checks that an always-convertible layout cannot bypass extents compatibility mandates.

Dependencies: includes `<mdspan>`, `CustomTestAccessors.h`, and `../CustomTestLayouts.h`.

Integration points: complements `conversion.pass.cpp` by checking mandated hard errors and expected libc++ static assertion messages.

Risks: expected diagnostics are sensitive to compiler and libc++ wording. The test is not executable and only covers two negative cases.

Test/build signals: unsupported before C++23. The verify runner expects compilation failure matching `expected-error` comments.
