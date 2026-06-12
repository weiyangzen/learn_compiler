# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdckdint.h

## Purpose
This header implements the C-style checked-integer arithmetic API on top of compiler overflow builtins for C++26.

## Important APIs/Data Structures
It requests `__cpp_lib_stdckdint_h` from `<bits/version.h>`, defines `__STDC_VERSION_STDCKDINT_H__`, and exposes three templates: `ckd_add`, `ckd_sub`, and `ckd_mul`. Each takes a result pointer plus two integer operands, statically requires signed-or-unsigned integer types, and returns a `bool` indicating overflow.

## Control Flow
The file defines `__glibcxx_want_stdckdint_h`, includes `version.h`, and only becomes active when `__cpp_lib_stdckdint_h` is present. The implementations live in `__gnu_cxx` unless Doxygen is generating docs, and each forwards to the relevant builtin overflow primitive. At the end the names are promoted with `using __gnu_cxx::ckd_*`.

## Dependencies
Direct dependencies are `<bits/version.h>`, `<type_traits>`, and `<concepts>`. The implementation also depends on internal trait `std::__is_signed_or_unsigned_integer` and GCC/Clang-style builtin overflow support.

## Integration Points
This is the public C compatibility layer for checked integer math. Its availability is controlled by `version.h`, and the actual arithmetic work is delegated to the compiler builtins.

## Risks
The API only exists when the feature macro is enabled, so consumers must tolerate it being absent in older modes or partial toolchains. The result semantics intentionally follow infinite-precision arithmetic plus conversion back to the destination type, which is stricter than naive machine overflow reasoning. Any compiler builtin mismatch would directly affect correctness.

## Test/Build Signals
Strong signals are compile tests that verify availability in C++26 mode and unit tests covering non-overflow, signed overflow, unsigned wrap, and mixed-width destination cases. The static assertions should also be exercised with invalid non-integer instantiations.
