# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/simple11.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `<string>`, `<deque>`, `<bitset>`, `<iostream>`, `<list>`, `<map>`, `<set>`, `<sstream>`, `<vector>`, `ext/slist`
- Harness directives: `// { dg-do run { target c++11 } }`; `// { dg-options "-g -O0" }`; `// { dg-final { note-test str "\"zardoz\"" } }`; `// { dg-final { regexp-test bs {std::(__debug::)?bitset = {\[0\] = 1, \[5\] = 1, \[7\] = 1}} } }`; `// { dg-final { regexp-test deq {std::(__debug::)?deque with 2 elements = {"one", "two"}} } }`; `// { dg-final { note-test deqiter {"one"} } }`; `// { dg-final { note-test deqiter0 {non-dereferenceable iterator for std::deque} } }`; `// { dg-final { regexp-test lst {std::(__cxx11::)?(__debug::)?list = {\[0\] = "one", \[1\] = "two"}} } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 41 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
