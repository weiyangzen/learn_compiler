# Research: sources/linux/tools/testing/selftests/bpf/jit_disasm_helpers.h

## Purpose
Declares JIT disassembly helper API.

## Important APIs/data structures
Declares `get_jited_program_text(int fd, char *text, size_t text_sz)`.

## Control flow
Header only.

## Dependencies
Includes `stddef.h`.

## Integration points
Used by tests that need JITed native instruction text.

## Risks
Callers must provide an adequate buffer and handle unsupported builds.

## Test/build signals
Compile/link success with `jit_disasm_helpers.c`.
