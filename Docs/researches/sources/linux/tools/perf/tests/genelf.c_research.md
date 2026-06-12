# Research: sources/linux/tools/perf/tests/genelf.c

## Purpose
This file tests JIT ELF generation through `jit_write_elf()`. It writes a small x86 instruction sequence into a temporary ELF image and treats successful generation as the test pass condition.

## Important APIs/data structures
The important API is `jit_write_elf(fd, code_addr, sym, code, code_size, ...)` from `util/genelf.h`, compiled only under `HAVE_JITDUMP`. The test uses a fixed byte array named `x86_code`, `mkstemp()`, `close()`, and `unlink()`.

## Control flow
`test__jit_write_elf()` is conditional. If JIT dump support is absent, it returns `TEST_SKIP`. If present, it creates `/tmp/perf-test-XXXXXX`, writes a JIT ELF symbol named `main`, closes and removes the temporary file, and returns failure only when `jit_write_elf()` reports an error.

## Dependencies
The file depends on libelf and perf's JIT dump support when `HAVE_JITDUMP` is defined. It also uses standard temporary-file and path APIs.

## Integration points
This covers the ELF writer used for JIT dump symbolization, where perf needs to materialize JITed code into ELF-like files so normal symbol handling can consume it.

## Risks
The test uses x86 bytes even though it may build on non-x86 platforms; since it only writes bytes into ELF output, it does not execute the code. It verifies writer success, not semantic correctness of the generated ELF contents.

## Test/build signals
Registered as `DEFINE_SUITE("Test jit_write_elf", jit_write_elf)`. A build without JIT dump support should skip cleanly. A supported build fails on temporary-file creation or nonzero `jit_write_elf()` return.
