# Research: sources/gcc/libgcobol/compat/t/Makefile

## Purpose

`compat/t/Makefile` is a small demonstration and smoke-test makefile for the COBOL compatibility library programs under `compat/lib/gnu`. It shows how to compile the compatibility `.cbl` sources with `gcobol`, link them into a test binary, and run a minimal executable check.

## Important APIs/Data Structures

- Tool and flag variables:
  `COBC = gcobol -g -O0`, `INCLUDE`, `FLAGS`, and the user-extensible `COBCFLAGS` / `LDFLAGS`.
- `COMPAT` is the key derived data set: it expands all `../lib/gnu/*.cbl` files into corresponding `.o` objects with `wildcard` and `subst`.
- Targets of interest are `test`, `smoke`, and the pattern rules for `%.o` and `%`.

## Control Flow

- `test` depends on `smoke` and immediately executes `./smoke`.
- `smoke` links `smoke.cbl` together with every compatibility object listed in `COMPAT`.
- Pattern rule `%.o : %.cbl` compiles compatibility sources to objects.
- Pattern rule `% : %.cbl` supports direct program builds from standalone COBOL sources.
- `ENV` is passed through each invocation, allowing callers to inject environment variables into the compiler or runtime command.

## Dependencies

- Requires a working `gcobol` executable in `PATH`.
- Includes copybooks/UDF directories from `../../posix/cpy` and `../../posix/udf`.
- Assumes `compat/lib/gnu` contains COBOL source files that can be compiled into linkable objects.
- Relies on `smoke.cbl` existing in the same directory as the makefile.

## Integration Points

- Demonstrates how the installed or built `gcobol` toolchain consumes the compatibility library sources.
- Exercises the same copybook/include layout that `libgcobol` installs through the main build system.
- Provides a lightweight manual verification path for compatibility helpers without touching the larger GCC build harness.

## Risks

- This is a hand-written example makefile, not an integrated automake test, so it can drift from the actual build/install layout.
- `COMPAT` blindly compiles every `../lib/gnu/*.cbl`; adding a new compatibility program can unexpectedly alter the smoke link set.
- There is no dependency management beyond make’s simple pattern rules, so include-file changes may require clean rebuilds in practice.
- Because `COBC` is hard-coded to `gcobol -g -O0`, production-like optimization or packaging issues will not be exercised here.

## Test/Build Signals

- `make test` is the primary signal: it must build `smoke` and successfully run it.
- Successful object generation for all compatibility `.cbl` files is an additional build health signal.
- The file is explicitly a smoke/demo harness rather than a comprehensive test suite.
