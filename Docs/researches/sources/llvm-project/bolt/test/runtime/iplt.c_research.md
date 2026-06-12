# Research: sources/llvm-project/bolt/test/runtime/iplt.c

## Purpose
This C runtime test verifies that indirect functions, including a custom IFUNC and a memcpy-resolving IFUNC, continue to work after BOLT optimization.

## Important APIs/data structures
It defines `foo`, resolver functions `resolver_foo` and `resolver_memcpy`, IFUNC declarations `ifoo` and `imemcpy`, and a `main` that validates copied integer contents before calling `ifoo`.

## Control flow
`main` copies `a` into `b` using `imemcpy`, checks equality, and prints `foo` through the resolved `ifoo` target.

## Dependencies
The test uses `%clang`, `lld`, libc `memcpy`, BOLT with `--use-old-text=0 --lite=0`, and `FileCheck`.

## Integration points
It targets BOLT handling of IPLT/IFUNC relocation and resolver-generated call targets under both `-O0` and `-O3`.

## Risks
Incorrect IFUNC relocation preservation can call the resolver at the wrong time, bypass `memcpy`, or break the custom function pointer target.

## Test/build signals
Both optimized `-O0` and `-O3` binaries must print `foo`.
