# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/debug_cxx11.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::forward_list` test objects
- `std::unordered_map` / `std::unordered_multimap` fixtures
- `std::unordered_set` / `std::unordered_multiset` fixtures

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `<forward_list>`, `<unordered_map>`, `<unordered_set>`, `<iostream>`
- Harness directives: `// { dg-do run { target c++11 } }`; `// { dg-options "-g -O0" }`; `// { dg-final { note-test flstiter0 {non-dereferenceable iterator for std::forward_list}} }`; `// { dg-final { note-test *flstiter1 {"dum"}} }`; `// { dg-final { note-test *flstiter2 {"dee"}} }`; `// { dg-final { note-test flst {std::__debug::forward_list = {[0] = "dee", [1] = "dum"}} } }`; `// { dg-final { note-test *flstciter {"dee"}} }`; `// { dg-final { note-test um {std::__debug::unordered_map with 1 element = {["zardoz"] = 23}} } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 10 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
