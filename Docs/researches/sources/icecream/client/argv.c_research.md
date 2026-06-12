# Research: sources/icecream/client/argv.c

## Purpose

This file provides argv-building, freeing, and response-file expansion utilities used by the client. It is adapted from libiberty and exists to normalize command lines before Icecream interprets them.

## Important APIs/data structures

The exported functions are `expandargv(int *argcp, char ***argvp)` and `freeargv(char **vector)`, declared in `argv.h`. Important internal helpers are `dupargv`, `consume_whitespace`, `only_whitespace`, and `buildargv`. The code implements shell-like quoting and backslash handling for response-file contents.

## Control flow

`expandargv` walks argv entries after `argv[0]`, looks for `@file` arguments, validates the target is a readable non-directory, reads its contents, tokenizes that content with `buildargv`, duplicates the original argv if needed, splices the parsed arguments into place, and rescans inserted arguments to support nested response files. A hard iteration limit of 2000 prevents infinite recursion.

## Dependencies

Dependencies are the declarations in `argv.h`, `config.h`, standard C library memory and string routines, filesystem calls such as `stat`, and stdio for reading response files.

## Integration points

This file lives in `libclient.a` according to `client/Makefile.am`, so it is part of the early command-line processing path before `analyse_argv` runs. `argv.h` exposes the interface across C and C++ compilation units.

## Risks

The tokenizer intentionally implements only a simple shell-like grammar; complex platform-specific quoting rules are out of scope. The function also exits the process directly on some malformed response-file conditions, which is convenient for a CLI tool but makes library-style reuse less forgiving.

## Test/build signals

There is no file-local test in the subset. Validation is indirect through successful client operation, build integration in `libclient.a`, and any higher-level Icecream tests run by CI.
