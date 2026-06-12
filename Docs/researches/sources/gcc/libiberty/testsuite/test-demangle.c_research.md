# Research: sources/gcc/libiberty/testsuite/test-demangle.c

## Purpose
Serves as the deterministic regression driver for the demangler and the GNU v3 ctor/dtor classifiers, comparing actual output to line-oriented expected-data files.

## Important APIs/Data Structures
Important local APIs are `get_line`, `protect_end`, `fail`, and `main`. Key data structures are `struct line` for resizable line buffers and several option flags (`no_params`, `is_v3_ctor`, `is_v3_dtor`, `ret_postfix`, `ret_drop`) that steer each test case.

## Control Flow
`get_line` reads arbitrarily long lines from `stdin`, skipping comment lines. `main` consumes test cases as groups of lines: options, mangled input, and expected output, with an optional second expected line for `--no-params`. It parses either legacy style names or `--format=...` / behavior flags, optionally guards the input string against overread with `mmap`/`munmap` page tricks, and then dispatches to either the ctor/dtor recognizers or `cplus_demangle`. Every mismatch is reported via `fail`, and the program exits nonzero when any case fails.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, `demangle.h`, optional `string.h`, optional `stdlib.h`, optional `unistd.h`, and optional `sys/mman.h`.

## Integration Points
`testsuite/Makefile.in` runs this binary against `demangle-expected`, `d-demangle-expected`, and `rust-demangle-expected`. It is the principal semantic correctness check for the demangler family in this file set.

## Risks
The option parser edits the option line buffer in place and depends on careful restoration of delimiters. The `protect_end` guard path is intentionally low-level and platform-dependent. The harness validates exact strings, so host-specific formatting changes can break expectations even when behavior is arguably acceptable.

## Test/Build Signals
Strong coverage signal: the testsuite Makefile wires this program into multiple `check-*demangle` targets. The final summary prints total tests and failures for easy automation.
