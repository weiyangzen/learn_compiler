# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/shared_ptr.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::shared_ptr` / `std::weak_ptr` states
- local test entry points/functions: `make`

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `<memory>`, `<iostream>`, `<cstdint>`
- Harness directives: `// { dg-do run { target c++11 } }`; `// { dg-options "-g -O0" }`; `// { dg-final { note-test esp "std::shared_ptr<int> (empty) = {get() = 0x0}" } }`; `// { dg-final { note-test ewp1 "std::weak_ptr<int> (empty) = {get() = 0x0}" } }`; `// { dg-final { note-test ewp2 "std::weak_ptr<int> (empty) = {get() = 0x0}" } }`; `// { dg-final { note-test sp1 "std::shared_ptr<int> (use count 2, weak count 0) = {get() = 0x12345678}" } }`; `// { dg-final { note-test wp1 "std::weak_ptr<int> (use count 1, weak count 2) = {get() = 0x12344321}" } }`; `// { dg-final { note-test wp2 "std::weak_ptr<int> (expired, weak count 1) = {get() = 0x56788765}" } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 7 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
