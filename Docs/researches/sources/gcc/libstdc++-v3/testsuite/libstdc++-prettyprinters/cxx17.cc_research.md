# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/cxx17.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::unordered_set` / `std::unordered_multiset` fixtures
- `std::shared_ptr` / `std::weak_ptr` states

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `<filesystem>`, `<any>`, `<optional>`, `<variant>`, `<string_view>`, `<string>`, `<map>`, `<unordered_set>`, `<memory>`, `<iostream>`
- Harness directives: `// { dg-options "-g -O0" }`; `// { dg-do run { target c++17 } }`; `// { dg-final { note-test str "\"string\"" } }`; `// { dg-final { note-test o {std::optional [no contained value]} } }`; `// { dg-final { note-test ob {std::optional = {[contained value] = false}} } }`; `// { dg-final { note-test oi {std::optional = {[contained value] = 5}} } }`; `// { dg-final { note-test op {std::optional = {[contained value] = 0x0}} } }`; `// { dg-final { regexp-test om {std::optional containing std::(__debug::)?map with 3 elements = {\[1\] = 2, \[3\] = 4, \[5\] = 6}} } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++17 } }`
- Contains 32 `dg-final` debugger expectations.
- Requires C++17 support for compilation or execution.
