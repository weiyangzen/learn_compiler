# Research: sources/gcc/libiberty/testsuite/Makefile.in

## Purpose
Defines how libiberty's local testsuite binaries are built and run after configure has substituted compiler, path, and feature variables.

## Important APIs/Data Structures
This is make logic rather than a C API. Important targets are `check`, `really-check`, `check-cplus-dem`, `check-d-demangle`, `check-rust-demangle`, `check-pexecute`, `check-expandargv`, `check-strtol`, `check-doubly-linked-list`, and `fuzz-demangler`. Important build variables include `TEST_COMPILE`, `INCDIR`, `CC`, `CFLAGS`, and `LIBCFLAGS`.

## Control Flow
`check` expands to either `really-check` or an empty target depending on the configured `@CHECK@` substitution. `really-check` builds the relevant test programs and runs them in sequence. Each binary target links either against `../libiberty.a` or, in the linked-list case, directly compiles a header-driven test. The file also defines cleaning targets that remove the produced executables.

## Dependencies
Depends on configure substitutions such as `@CC@`, `@CFLAGS@`, `@DEFS@`, `@SHELL@`, and `@CHECK@`, plus the parent `../libiberty.a` archive and the listed `.c` sources.

## Integration Points
This file is the orchestration layer tying together the test drivers in `testsuite/` with the built libiberty archive. It is the clearest build-time link between the portability functions and their regression tests.

## Risks
As a generated `.in` file it is not the preferred hand-edit point. The test coverage is selective: many libiberty compatibility files in the work item are not exercised here. Test execution also assumes the built programs can be run from the testsuite directory with relative paths like `./test-pexecute`.

## Test/Build Signals
The target graph is itself the main build signal. It explicitly shows that `test-demangle`, `test-pexecute`, `test-expandargv`, `test-strtol`, `test-doubly-linked-list`, and `demangler-fuzzer` are maintained binaries.
