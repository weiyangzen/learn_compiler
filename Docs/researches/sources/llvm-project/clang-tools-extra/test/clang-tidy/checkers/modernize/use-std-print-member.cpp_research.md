# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-print-member.cpp

## Purpose
This test validates `modernize-use-std-print` for member printf-like and fprintf-like functions.

## Important APIs/Data Structures
`MyClass` declares templated `printf` and `fprintf` member functions. Calls use object, pointer, dereferenced pointer, a separate `MyStruct *` output-like argument, and a derived class.

## Control Flow
The check is configured with member function names and replacement member names `print` and `println`. It rewrites dot, arrow, and dereference calls while preserving receiver expressions and fprintf-style first arguments.

## Dependencies
It depends on `<cstdio>`, `<string.h>`, member-call matching, inheritance-aware lookup, and printf format conversion.

## Integration Points
The file covers the member-call path for print modernization, including derived-class receivers and receiver-preserving fix-it generation.

## Risks
The fixer must not turn member calls into free calls or lose the output argument for fprintf-like members. Receiver syntax preservation is the main source-range risk.

## Test/Build Signals
Passing requires fixes to `myclass.print`, `pmyclass->print`, `(*pmyclass).print`, corresponding `println` calls, and the derived-class call.
