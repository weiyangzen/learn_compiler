# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/compat.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::unique_ptr` instances including custom deleter cases
- `std::shared_ptr` / `std::weak_ptr` states
- `std::atomic` values used for pretty-printer coverage

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Harness directives: `// { dg-options "-g -O0" }`; `// { dg-do run { target c++11 } }`; `// { dg-final { regexp-test uptr {std::unique_ptr.datum. = {get\(\) = 0x.*}} } }`; `// { dg-final { regexp-test ruptr {std::unique_ptr.datum. = {get\(\) = 0x.*}} } }`; `// { dg-final { note-test o {std::optional [no contained value]} } }`; `// { dg-final { note-test ob {std::optional = {[contained value] = false}} } }`; `// { dg-final { note-test oi {std::optional = {[contained value] = 5}} } }`; `// { dg-final { note-test op {std::optional = {[contained value] = 0x0}} } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 9 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
