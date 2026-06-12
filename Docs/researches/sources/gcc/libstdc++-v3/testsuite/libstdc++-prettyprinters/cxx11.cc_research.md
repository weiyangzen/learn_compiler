# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/cxx11.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- compile-time checks via `static_assert`
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::forward_list` test objects
- `std::unordered_map` / `std::unordered_multimap` fixtures
- `std::unordered_set` / `std::unordered_multiset` fixtures
- `std::unique_ptr` instances including custom deleter cases
- `std::error_code` and `std::error_condition` values
- `std::atomic` values used for pretty-printer coverage

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.
- It also contains 2 `static_assert` checks, which means some guarantees are validated during template instantiation or constant evaluation.

## Dependencies
- Direct headers: `<forward_list>`, `<unordered_map>`, `<unordered_set>`, `<string>`, `<memory>`, `<iostream>`, `<future>`, `<initializer_list>`, `<atomic>`, `../util/testsuite_allocator.h`
- Harness directives: `// { dg-do run { target c++11 } }`; `// { dg-options "-g -O0" }`; `// { dg-final { regexp-test efl "empty std::(__debug::)?forward_list" } }`; `// { dg-final { regexp-test refl "empty std::(__debug::)?forward_list" } }`; `// { dg-final { regexp-test fl {std::(__debug::)?forward_list = {\[0\] = 1, \[1\] = 2}} } }`; `// { dg-final { regexp-test rfl {std::(__debug::)?forward_list = {\[0\] = 1, \[1\] = 2}} } }`; `// { dg-final { regexp-test eum "std::(__debug::)?unordered_map with 0 elements" } }`; `// { dg-final { regexp-test reum "std::(__debug::)?unordered_map with 0 elements" } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 2 `static_assert` checks.
- Contains 47 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
