# Research: sources/llvm-project/lldb/test/API/functionalities/limit-debug-info/onetwo.h

## Purpose
- Header fixture for tests type completion and expression behavior when debug info is intentionally incomplete; it defines the shared type/function contract used by companion translation units.
- It is part of the `limit-debug-info` scenario and is used only by the listed LLDB API fixture files.

## Important APIs/Data Structures
- Defines type `One` used by debugger type lookup/expression tests.
- Defines type `Two` used by debugger type lookup/expression tests.

## Control Flow
- The header has no standalone runtime entry point.
- Included translation units instantiate the declared classes/functions/globals and expose them to LLDB expression/type completion tests.
- Namespaces and inheritance/member relationships in the header are the debugger-visible data model.

## Dependencies
- Depends on the paired Makefile/test harness in the same listed fixture area.
- Debugger-facing behavior depends on compiler-emitted symbols, sections, debug info, and source line tables.

## Integration Points
- Pairs with Python tests in `sources/llvm-project/lldb/test/API/functionalities/limit-debug-info` that launch, break, step, inspect memory, or query modules.
- Build output is consumed as `a.out`, shared libraries, stripped binaries, or object fixtures depending on the local Makefile.

## Risks
- Changing type names or namespaces breaks expression strings in the Python tests.
- Altering inheritance/member layout changes incomplete-type and completion expectations.
- Header-only declarations must remain consistent with definitions in the paired listed `.cpp` files.

## Test and Build Signals
- Compiled by the local LLDB test Makefile or default test-suite build rules.
- The file mainly signals the existence/shape of a build artifact.
- Line count: 66; empty file: False.
