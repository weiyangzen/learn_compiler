# Research: sources/llvm-project/libcxx/test/libcxx/utilities/exception_guard.odr.sh.cpp

## Purpose
Checks that `std::__exception_guard` definitions do not violate ODR when translation units are compiled with and without exceptions.

## Important APIs/Data Structures
`std::__exception_guard<Rollback>`, `typeid`, `std::strcmp`, and lit multi-command build steps.

## Control Flow
Lit compiles the same source twice, once with `-fexceptions` and once with `-fno-exceptions`, links both objects, and runs. The exceptions-enabled TU compares its typeinfo name against a function emitted by the no-exceptions TU and expects them to differ.

## Dependencies
Requires RTTI, private exception guard header, cassert, cstring, typeinfo, and lit `%{cxx}` build substitutions.

## Integration Points
Protects ABI/link behavior for an internal utility whose implementation changes with exception support.

## Risks
Relies on typeinfo names and dual compilation of the same file. RTTI-disabled configurations skip the test.

## Test/Build Signals
Passing means mixed exception-mode TUs link and expose distinct guard types as intended.
