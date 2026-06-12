# Research: sources/gcc/libstdc++-v3/src/experimental/contract26.cc

## Purpose
This file implements default reporting and forwarding hooks for C++26 contracts violations in libstdc++ experimental support.

## Important APIs/Data Structures
- `__handle_contract_violation(const std::contracts::contract_violation&) noexcept`
- `std::contracts::invoke_default_contract_violation_handler(...)`
- Weak symbol `handle_contract_violation(...)`
- Inline-version compatibility forwarders with mangled `extern "C"` names
- Contract metadata queries: `location()`, `kind()`, `semantic()`, `mode()`, `comment()`, `is_terminating()`

## Control Flow
Reporting flow:
1. Compile-time guard requires `__cpp_lib_contracts`.
2. In hosted verbose builds, `__handle_contract_violation` writes a structured diagnostic to `std::cerr`.
3. It prints function/file/line/comment, then decodes assertion kind, evaluation semantic, detection mode, and termination status.
4. For `evaluation_exception`, it queries the current exception type and tries to demangle it with `__cxa_demangle`.
5. Public handlers forward to `__handle_contract_violation`, with a weak top-level hook so user code can override behavior.
6. When inline versioning is enabled, extra `extern "C"` forwarders provide symbol names expected by the compiler.

## Dependencies
- `<contracts>`
- Optional hosted/verbose diagnostics via `<iostream>` and `<cxxabi.h>`

## Integration Points
- Serves as the runtime handling endpoint for contract violations emitted by the compiler/runtime.
- Exposes both namespaced and weak global hooks, plus symbol-name adapters for inline-versioned builds.

## Risks
- Diagnostic output is conditional on `_GLIBCXX_HOSTED && _GLIBCXX_VERBOSE`; silent behavior differs across build modes.
- The weak override point means actual runtime behavior can be replaced externally.
- Demangling allocates memory but the file does not show explicit cleanup of the returned buffer.

## Test/Build Signals
- `Makefile.am` compiles this file with `-std=gnu++26 -fcontracts`.
- Important tests include each assertion kind/mode/semantic, override of the weak handler, and symbol compatibility when inline versioning is enabled.
