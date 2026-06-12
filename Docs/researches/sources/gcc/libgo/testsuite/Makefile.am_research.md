# Research: sources/gcc/libgo/testsuite/Makefile.am

## Purpose
This Automake source file defines the libgo testsuite harness at a high level. It wires DejaGnu/Expect into the testsuite directory and sets the environment used to run installed or just-built GCC pieces during tests.

## Important APIs/data structures
- `AUTOMAKE_OPTIONS = foreign dejagnu`: enables DejaGnu-flavored automake support.
- `EXPECT` and `RUNTEST`: shell-selected paths to local or system `expect`/`runtest`.
- `EXTRA_DEJAGNU_SITE_CONFIG = libgo-test-support.exp`.
- `AM_RUNTESTFLAGS = "TEST_GCC_EXEC_PREFIX=$(libdir)/gcc"`.
- `CLEANFILES = *.log *.sum`.

## Control flow
There is no runtime logic beyond make-variable expansion. The file chooses local sibling builds of Expect/DejaGnu when available, otherwise falls back to system binaries. It injects a GCC exec-prefix into DejaGnu runs so tests find the intended installed-tree artifacts even when `-B` is also in play.

## Dependencies
- Automake and DejaGnu support.
- `libgo-test-support.exp`.
- A configured GCC/libgo build tree exposing `$(libdir)/gcc`.

## Integration points
- Generates `testsuite/Makefile.in`.
- Controls how `make check` invokes libgo DejaGnu tests and where it looks for compiler support files.

## Risks
- Local-vs-system fallback paths can mask version skew in Expect/DejaGnu.
- Misconfigured `TEST_GCC_EXEC_PREFIX` can accidentally run against the wrong GCC support tree.

## Test/build signals
- This file is the source for generated `Makefile.in`.
- Presence of `CLEANFILES` for `.log`/`.sum` indicates standard DejaGnu result artifacts.
