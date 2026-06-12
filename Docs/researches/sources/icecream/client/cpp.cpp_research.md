# Research: sources/icecream/client/cpp.cpp

## Purpose

This file runs the client-side preprocessing step for Icecream or bypasses it when the input is already preprocessed. It is the stage that materializes the source stream sent into local or remote compilation.

## Important APIs/data structures

The exposed functions are `bool dcc_is_preprocessed(const string &sfile)` and `pid_t call_cpp(CompileJob &job, int fdwrite, int fdread = -1)`, declared through `client.h`. The function relies on the `CompileJob` flag partitions built earlier by `analyse_argv`.

## Control flow

`dcc_is_preprocessed` recognizes `.i` and `.ii` suffixes. `call_cpp` then forks: the parent closes the write end and returns the child PID, while the child closes the read end, restores SIGPIPE handling, and chooses between two execution paths. For preprocessed inputs it execs `/bin/cat` on the input file. Otherwise it assembles a compiler command from local and rest flags, strips or rewrites options that make no sense for preprocessing such as PCH/module flags, appends `-E` and optionally `-frewrite-includes` or `-fdirectives-only`, redirects stdout to the provided file descriptor, increments the recursion safeguard, and `execv`s the compiler.

## Dependencies

Dependencies include `client.h`, compile-job helpers such as `find_compiler`, `compiler_only_rewrite_includes`, `compiler_is_clang`, and utility/logging helpers like `flush_debug`, `log_perror`, and `dcc_ignore_sigpipe`. It also uses `fork`, `close`, `dup2`, `execv`, `access`, and standard library containers.

## Integration points

This file is downstream of `analyse_argv`: it consumes the already-partitioned flags and input filename stored in `CompileJob`. `client/Makefile.am` includes it in `libclient.a`, making it part of the normal Icecream client execution path.

## Risks

The option-pruning logic is heuristic. In particular, the PCH detection only checks straightforward file accessibility and may miss cases where headers are found via include paths. Exec failure handling is robust but late, so misbuilt argument vectors fail only at process-launch time.

## Test/build signals

As with the other client sources, validation is indirect through successful library builds and broader Icecream tests and CI runs rather than a dedicated unit test in this subset.
