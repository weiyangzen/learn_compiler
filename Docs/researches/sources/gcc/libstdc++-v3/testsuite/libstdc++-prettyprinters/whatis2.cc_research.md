# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/whatis2.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::forward_list` test objects
- `std::unordered_map` / `std::unordered_multimap` fixtures
- `std::unordered_set` / `std::unordered_multiset` fixtures
- `std::unique_ptr` instances including custom deleter cases

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `<string>`, `<iostream>`, `<regex>`, `<memory>`, `<deque>`, `<forward_list>`, `<list>`, `<vector>`, `<map>`, `<set>`
- Harness directives: `// { dg-do run { target c++11 } }`; `// { dg-options "-g -O0" }`; `// { dg-final { whatis-test string_holder "holder<std::string>" } }`; `// { dg-final { whatis-test ios_holder "holder<std::ios>" } }`; `// { dg-final { whatis-test streambuf_holder "holder<std::streambuf>" } }`; `// { dg-final { whatis-test istream_holder "holder<std::istream>" } }`; `// { dg-final { whatis-test ostream_holder "holder<std::ostream>" } }`; `// { dg-final { whatis-test iostream_holder "holder<std::iostream>" } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 42 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
