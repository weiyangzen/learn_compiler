# Research: sources/llvm-project/libc/config/linux/x86_64/headers.txt

## Purpose
Declares public headers for x86_64 Linux LLVM libc.

## Important APIs/data structures
`TARGET_PUBLIC_HEADERS` includes the broadest Linux header set in this subset, including arpa/inet, complex, dirent, dlfcn, fenv, math, nl_types, pthread, signal, spawn, many sys headers, ucontext, unistd, wchar, and wctype. Regex is conditionally appended.

## Control flow
The base list is assigned unconditionally. Experimental regex is appended under `LLVM_LIBC_FULL_BUILD` and `LLVM_LIBC_ENABLE_EXPERIMENTAL_ENTRYPOINTS`.

## Dependencies
Depends on all listed header targets and consistency with x86_64 entrypoint selection plus exclusion pruning.

## Integration points
Defines the public include surface for the main x86_64 Linux LLVM libc target.

## Risks
Some headers may declare APIs removed by feature checks in `exclude.txt`. Experimental regex remains gated and should not be assumed stable.

## Test/build signals
Header generation, full-build install packaging, x86_64 compile tests, and experimental regex builds are direct signals.
