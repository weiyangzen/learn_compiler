# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/headers/stdatomic.h/c_compat.cc

## Purpose
This testcase validates the header-level contract for `<atomic>` or `<stdatomic.h>`, such as availability, macros, type aliases, or language-version gating. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. One of the explicit compile-time checks is `is_same<atomic_bool, _Atomic(bool)>`.

## Important APIs/Data Structures
Headers under test: `<stdatomic.h>`, `<stdint.h>`, `<stddef.h>`. Key library types/specializations: `atomic_flag`. Notable APIs exercised: `atomic_is_lock_free`, `atomic_store`, `atomic_store_explicit`, `atomic_load`, `atomic_load_explicit`, `atomic_exchange`, `atomic_exchange_explicit`, `atomic_compare_exchange_weak`, `atomic_compare_exchange_strong`, `atomic_compare_exchange_weak_explicit`, `atomic_compare_exchange_strong_explicit`, `atomic_fetch_add`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. Compile-time gating is significant because `static_assert` enforces `is_same<atomic_bool, _Atomic(bool)>` and `is_same<atomic_char, _Atomic(char)>`.

## Dependencies
Included headers: `<stdatomic.h>`, `<stdint.h>`, `<stddef.h>`. DejaGNU directives: `dg-do compile { target c++23 }`, `dg-add-options no_pch`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior.

## Test/Build Signals
Directive summary: `dg-do compile { target c++23 }`, `dg-add-options no_pch`. Compile-time signal: 8 `static_assert` checks appear in the file. Build signal: success is determined without a standalone runtime entry point.
