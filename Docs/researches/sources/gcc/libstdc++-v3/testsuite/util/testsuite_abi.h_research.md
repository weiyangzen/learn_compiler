# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi.h

## Purpose
Declares the public data structures and functions used by the libstdc++ ABI comparison tool.

## Important APIs/Data Structures
- `struct symbol` stores category, mangled and demangled names, object size, version metadata, and designation status.
- Nested enums classify category (`function`, `object`, `tls`, `uncategorized`), designation (`existing`, `added`, `subtracted`, `undesignated`), version status, and compatibility bit masks.
- `typedef ... symbols` defines the symbol-table container as an unordered map from name to `symbol`.
- Declares `check_version`, `check_compatible`, `has_symbol`, `get_symbol`, `examine_symbol`, `compare_symbols`, `create_symbols`, and `demangle`.

## Control Flow
- This header contains declarations only.
- It establishes the type contract used by `testsuite_abi.cc` and `testsuite_abi_check.cc`.

## Dependencies
- Standard string, locale, and exception headers.
- Conditional use of `std::unordered_map`, `_GLIBCXX_STD_C`, or `std::tr1::unordered_map` depending on language mode and debug configuration.
- `<cxxabi.h>` for demangling support.

## Integration Points
- Shared by the ABI parser/comparator implementation and its CLI wrapper.
- The conditional `unord` namespace alias keeps the same API surface across older and newer language modes.
- `extern "C"` declarations for `examine_symbol` and `compare_symbols` make the tool callable from C-style build/test scripts if needed.

## Risks
- The copied `symbol` constructor omits `raw_name`, which could matter if copied symbols were expected to preserve it exactly.
- The interface is tightly bound to the implementation’s parsing and version-policy model.
- Use of old-style exception specifications (`throw()`) in declarations like `has_symbol` reflects legacy code and can be brittle across standards modes.

## Test/Build Signals
- Build success depends on the correct unordered-map namespace selection for the active standard mode.
- The header is a stable contract point; downstream failures usually indicate ABI-tool implementation drift.
