# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/filesystem-ts.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `experimental/filesystem`, `<iostream>`
- Harness directives: `// { dg-options "-g -O0 -lstdc++fs" }`; `// { dg-do run { target c++11 } }`; `// { dg-require-filesystem-ts "" }`; `// { dg-final { note-test path0 {experimental::filesystem::path ""} } }`; `// { dg-final { note-test path1 {experimental::filesystem::path "filename"} } }`; `// { dg-final { note-test path2 {experimental::filesystem::path "/dir/." = {[root-directory] = "/", [1] = "dir", [2] = "."}} } }`; `// { dg-final { gdb-test SPOT } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 4 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
