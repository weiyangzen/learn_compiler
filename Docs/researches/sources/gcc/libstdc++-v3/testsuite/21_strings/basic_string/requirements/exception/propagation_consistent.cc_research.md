# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/requirements/exception/propagation_consistent.cc

## Purpose
This file checks exception-safety requirements for `basic_string` and debug-string variants.
Relevant standard-mode signals in the file: `c++11`.

## Important APIs/Data Structures
- `std::basic_string`
- `__gnu_debug::basic_string`
- `std::char_traits`
- `__gnu_cxx::throw_allocator_limit` fault-injection allocator
- allocator fault-injection support from `exception/safety.h`

## Control Flow
- Defines and drives `main()`, with `main()` acting as the entry point.

## Dependencies
- Header dependencies: `<string>`, `<debug/string>`, `<exception/safety.h>`.

## Integration Points
- Touches `<debug/string>`, so it simultaneously exercises the debug-mode string wrapper and the normal library surface.
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- The runtime checks are example-based, so untested sizes, encodings, and iterator categories can still hide edge-case bugs.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do run { target c++11 } }`; `// { dg-require-cstdint "" }`.
