# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/locale.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`
- `std::locale` facets/locales
- local test entry points/functions: `main`

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `<locale>`, `<testsuite_hooks.h>`
- Harness directives: `// { dg-do run }`; `// { dg-options "-g -O0" }`; `// { dg-require-namedlocale "fr_FR.ISO8859-15" }`; `// { dg-require-namedlocale "de_DE.ISO8859-15" }`; `// { dg-require-namedlocale "en_US.ISO8859-1" }`; `// { dg-final { note-test l1 {std::locale = "C"} } }`; `// { dg-final { regexp-test l2 {std::locale = "fr_FR.ISO8859-15(@euro)?"} } }`; `// { dg-final { regexp-test l3 {std::locale = "fr_FR.ISO8859-15(@euro)?" with "LC_TIME=de_DE.ISO8859-15(@euro)?"} } }`
- Depends on libstdc++ testsuite assertion macros from `testsuite_hooks.h`.
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.
- Requires specific installed locales on the test machine.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run }`
- Contains 8 `dg-final` debugger expectations.
- Locale prerequisites are explicit in `dg-require-namedlocale` directives.
