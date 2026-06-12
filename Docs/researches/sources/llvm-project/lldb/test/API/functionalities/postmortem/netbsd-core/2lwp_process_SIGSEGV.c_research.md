# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/netbsd-core/2lwp_process_SIGSEGV.c

## Purpose
Defines a small NetBSD crash program used to generate or pair with a saved postmortem core fixture.

## Important APIs and Data Structures
Declared includes are `lwp.h`, `stddef.h`, `stdlib.h`, `unistd.h`, `signal.h`. Important functions are `bar`, `foo`, `lwp_main`, `main`. Important structs/classes are None declared directly.. Globals include `sem`, `ssize`. Fixture markers include `_lwp_create`.

## Control Flow
Control builds an intentional stack through `main`, `foo`, `bar`, or an LWP entry point, then writes through a null pointer or raises a signal to produce the saved core shape.

## Dependencies
Dependencies are limited to the source-level includes, compiler support for the language features used, and LLDB test macros such as `LLDB_TEST_API` or `LLDB_DYLIB_EXPORT` where present. The visible include set is `lwp.h`, `stddef.h`, `stdlib.h`, `unistd.h`, `signal.h`.

## Integration Points
The file is compiled by the sibling Makefile and consumed by the paired Python API test as the inferior executable, shared library, or saved-core generator.

## Risks
Risks include optimizing away expected frames or locals, platform ABI differences, missing debug info, source-marker text drift, and deliberate crashes changing before LLDB can capture the intended state.

## Test and Build Signals
Signals are successful fixture compilation, expected breakpoint or crash stop, and paired API assertions that inspect frames, variables, exported symbols, or diagnostics.
