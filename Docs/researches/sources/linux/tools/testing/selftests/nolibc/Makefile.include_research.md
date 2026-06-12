# Research: sources/linux/tools/testing/selftests/nolibc/Makefile.include

## Purpose
`Makefile.include` centralizes compiler-flag probes and source lists for nolibc selftests. It selects portable test CFLAGS, optional stack-protector/sanitizer flags, and the common nolibc test source files.

## Important APIs/Data Structures
Variables include `__CFLAGS_STACKPROTECTOR`, `_CFLAGS_STACKPROTECTOR`, `_CFLAGS_SANITIZER`, `CFLAGS_NOLIBC_TEST`, and `NOLIBC_TEST_SOURCES`. It uses make helper functions `cc-option` and `try-run` provided by the including makefiles.

## Control Flow
The file probes whether stack protector flags generate a reference to `__stack_chk_guard`; if so, it enables those flags. It probes for undefined-behavior sanitizer trap support. `CFLAGS_NOLIBC_TEST` defaults to size-optimized, C89, warning-heavy, low-metadata flags plus optional stack protector and sanitizer support. `NOLIBC_TEST_SOURCES` lists the three C files used by both nolibc and libc test binaries.

## Dependencies
Requires the including makefile to define `CC`, `cc-option`, `try-run`, and optionally `CLANG_CROSS_FLAGS`. It assumes source files `nolibc-test.c`, `nolibc-test-linkage.c`, and `nolibc-test-ignore-errno.c` exist in the selftests/nolibc directory.

## Integration Points
Included by `sources/linux/tools/testing/selftests/nolibc/Makefile` and likely compatible with other nolibc build entry points. It gives a single source of truth for nolibc test flags and source membership.

## Risks
Feature probes execute compiler commands during make evaluation, so cross-compiler or restricted environments can affect selected flags. `_CFLAGS_STACKPROTECTOR` and `_CFLAGS_SANITIZER` are defaulted with `?=`, allowing overrides but also making environment values influential. C89 and strict warnings can surface compiler-specific diagnostics.

## Test/Build Signals
There is no standalone target. Its correctness is observed through successful `nolibc-test` and `libc-test` builds and through expected optional flag selection in verbose make output.
