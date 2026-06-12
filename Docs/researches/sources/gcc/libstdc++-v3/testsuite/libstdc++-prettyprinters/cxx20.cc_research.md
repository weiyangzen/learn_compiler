# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/cxx20.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- compile-time checks via `static_assert`
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::shared_ptr` / `std::weak_ptr` states
- `std::atomic` values used for pretty-printer coverage

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.
- It also contains 2 `static_assert` checks, which means some guarantees are validated during template instantiation or constant evaluation.

## Dependencies
- Direct headers: `<array>`, `<compare>`, `<iostream>`, `<memory>`, `<span>`
- Harness directives: `// { dg-options "-g -O0 -std=gnu++20" }`; `// { dg-do run { target c++20 } }`; `// { dg-final { note-test c1 "std::strong_ordering::equal" } }`; `// { dg-final { note-test c2 "std::strong_ordering::less" } }`; `// { dg-final { note-test c3 "std::strong_ordering::greater" } }`; `// { dg-final { note-test c4 "std::weak_ordering::equivalent" } }`; `// { dg-final { note-test c5 "std::weak_ordering::less" } }`; `// { dg-final { note-test c6 "std::weak_ordering::greater" } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++20 } }`
- Contains 2 `static_assert` checks.
- Contains 16 `dg-final` debugger expectations.
- Requires C++20 support for compilation or execution.
