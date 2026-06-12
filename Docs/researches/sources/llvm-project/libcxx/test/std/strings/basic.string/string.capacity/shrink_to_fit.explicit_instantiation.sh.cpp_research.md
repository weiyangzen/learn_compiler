# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.capacity/shrink_to_fit.explicit_instantiation.sh.cpp

## Purpose
This shell-style libc++ regression test checks that `std::basic_string` can be explicitly instantiated with a custom 16-bit character type and traits while still linking and using `shrink_to_fit()` across translation units.

## Important APIs/Data Structures
It defines `char16`, `string16_char_traits`, and `using string16 = std::basic_string<char16, string16_char_traits>`. The public API under test is `string16::shrink_to_fit()`, with `extern template` and explicit template instantiation split between `TU1` and `TU2`.

## Control Flow
The `RUN:` lines compile the same file twice with `-DTU1` and `-DTU2`, then link the two objects. One translation unit declares the extern template and calls `shrink_to_fit`; the other owns the explicit instantiation so the test catches missing or incorrectly emitted string members.

## Dependencies
The file depends on `<cstdint>`, `<ios>`, `<string>`. These provide `std::basic_string`, assertions, allocator/iterator fixtures, feature-test macros, and any operation-specific helpers used directly by this test.

## Integration Points
This test integrates with the libc++ string capacity test suite and guards the observable contract of `shrink_to_fit.explicit_instantiation.sh.cpp` across standard strings and allocator-specialized `basic_string` instantiations. It also feeds implementation-specific confidence through invariant and ASan checks where present.

## Risks
The risk is ABI or template-instantiation drift for unusual character/traits combinations, especially members that are not instantiated until called. Because this is a build/link regression test, failure may appear as an unresolved symbol rather than a runtime assertion.

## Test/Build Signals
Build/test signals include lit `UNSUPPORTED` feature gates, explicit lit compile/link commands. The lit `RUN:` commands are themselves the primary build signal for this file. Lit constraints/directives recorded in the file: `UNSUPPORTED: no-localization`.
