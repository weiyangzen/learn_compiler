# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/chrono.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `<chrono>`, `<iostream>`
- Harness directives: `// { dg-options "-g -O0 -std=gnu++20" }`; `// { dg-do run { target c++20 } }`; `// { dg-additional-options "-DTEST_ZONED_TIME" { target tzdb } }`; `// { dg-final { note-test just_a_sec {std::chrono::duration = { 1s }} } }`; `// { dg-final { note-test just_a_moment {std::chrono::duration = { 5001us }} } }`; `// { dg-final { note-test pie {std::chrono::duration = { 2.72[22/7]s }} } }`; `// { dg-final { note-test half_past_epoch {std::chrono::sys_time = { 1800s [1970-01-01 00:30:00] }} } }`; `// { dg-final { note-test utc {std::chrono::utc_time = { 467664h }} } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++20 } }`
- Contains 27 `dg-final` debugger expectations.
- Requires C++20 support for compilation or execution.
