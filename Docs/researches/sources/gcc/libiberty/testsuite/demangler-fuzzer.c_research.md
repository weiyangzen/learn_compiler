# Research: sources/gcc/libiberty/testsuite/demangler-fuzzer.c

## Purpose
Generates large volumes of random Itanium-mangled-looking strings to stress the C++ demangler for crashes and memory-safety failures.

## Important APIs/Data Structures
Main entry points are `print_usage` and `main`. Important state is the stack buffer `symbol[2 + MAXLEN + 1]` preseeded with `_Z`, the `DEFAULT_MAXCOUNT` limit, and the printable-byte range `ALPMIN..ALPMAX`.

## Control Flow
`main` parses `-h`, `-s`, and `-m` via `getopt`, chooses a seed from either the command line or `time(NULL)`, and then loops until the count limit is reached. Each iteration fills the suffix after `_Z` with random printable bytes, NUL-terminates the buffer, and calls `cplus_demangle` with `DMGL_AUTO | DMGL_ANSI | DMGL_PARAMS`. It never checks semantic correctness; the goal is simply to survive many random inputs.

## Dependencies
Includes standard I/O, `stdlib.h`, `unistd.h`, `time.h`, and `demangle.h`. It relies on `rand`, `srand`, `atoi`, `printf`, and the demangler entry point.

## Integration Points
Built by the testsuite `fuzz-demangler` target. It complements deterministic expected-output tests by exploring a wider input space for robustness issues.

## Risks
The fuzzer is shallow by modern standards: it uses only printable bytes, only a fixed `_Z` prefix, and has no minimization or coverage feedback. It also leaks the returned demangled string if the demangler allocates memory, which is acceptable for a short-lived crash fuzzer but worth noting.

## Test/Build Signals
`testsuite/Makefile.in` contains a `demangler-fuzzer` build target and `fuzz-demangler` run target. Runtime output reports the seed, making failing runs reproducible.
