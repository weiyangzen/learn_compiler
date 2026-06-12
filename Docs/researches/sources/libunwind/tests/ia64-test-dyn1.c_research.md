# Research: sources/libunwind/tests/ia64-test-dyn1.c

## Purpose
Tests IA64 dynamic unwind registration by cloning functions at runtime and attaching explicit dynamic region descriptions.

## Important APIs/Data Structures
`create_func()`, `make_executable()`, `_U_dyn_register()`, `_U_dyn_cancel()`, `_U_dyn_op_*()` builders, `flush_cache()`, `mprotect()`.

## Control Flow
Clones several IA64 assembly functions into executable heap memory, constructs dynamic unwind region lists for their prologues/epilogues, registers those regions with libunwind, then calls the cloned functions and checks their results before unregistering the metadata.

## Dependencies
Uses [flush-cache.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/flush-cache.h) and [ia64-dyn-asm.S](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/ia64-dyn-asm.S).

## Integration Points
Built as `ia64-test-dyn1` with `ia64-dyn-asm.S`, `flush-cache.S`, and `flush-cache.h` in `tests/Makefile.am`.

## Risks
Dynamic function descriptors, executable memory, and synthetic unwind regions all have to agree. IA64 GP handling is especially easy to get wrong.

## Test/Build Signals
Included in the IA64 test utility set and invoked by `run-ia64-test-dyn1` according to `Makefile.am`.
