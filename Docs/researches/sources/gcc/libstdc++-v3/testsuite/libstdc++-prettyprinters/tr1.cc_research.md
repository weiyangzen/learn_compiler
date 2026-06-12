# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-prettyprinters/tr1.cc

## Purpose
- This debugger-facing test builds representative libstdc++ objects and embeds `dg-final` GDB expectations so the Python pretty-printers can be validated against concrete container/value layouts.

## Important APIs/Data Structures
- `dg-final` GDB expectations such as `note-test`, `regexp-test`, and `whatis-test`

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Runtime code mainly builds representative values and leaves a marked stop point for the DejaGnu/GDB harness; the real pass criteria come from `dg-final` debugger commands at the end of the file.

## Dependencies
- Direct headers: `tr1/unordered_map`, `tr1/unordered_set`, `<string>`, `<iostream>`
- Harness directives: `// { dg-do run }`; `// { dg-options "-g -O0" }`; `// { dg-final { note-test eum "std::tr1::unordered_map with 0 elements" } }`; `// { dg-final { note-test eumm "std::tr1::unordered_multimap with 0 elements" } }`; `// { dg-final { note-test eus "std::tr1::unordered_set with 0 elements" } }`; `// { dg-final { note-test eums "std::tr1::unordered_multiset with 0 elements" } }`; `// { dg-final { note-test uom {std::tr1::unordered_map with 2 elements = {[3] = "seven", [5] = "three"}} } }`; `// { dg-final { note-test uomm {std::tr1::unordered_multimap with 2 elements = {[5] = "three", [5] = "seven"}} } }`
- Requires a DejaGnu + GDB environment because success is expressed through debugger-side `dg-final` commands.

## Integration Points
- Acts as a contract test between libstdc++ runtime layouts and the debugger-side pretty-printer scripts.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Debugger tests are exposed to GDB version differences, pretty-printer output formatting drift, and ABI/layout changes in libstdc++ internals.

## Test/Build Signals
- Primary mode: `// { dg-do run }`
- Contains 9 `dg-final` debugger expectations.
