# Research: sources/linux/tools/testing/selftests/bpf/jit_disasm_helpers.c

## Purpose
Retrieves and disassembles JITed BPF program machine code for selftest assertions.

## Important APIs/data structures
Exports `get_jited_program_text(fd, text, text_sz)`. When LLVM disassembler support is enabled, it uses local label tracking, symbol lookup, and LLVM disassembly contexts; otherwise a stub implementation is compiled.

## Control flow
The full implementation queries program info, obtains JITed image bytes, initializes LLVM targets once, disassembles instructions, labels branch targets, and writes text into the caller buffer. The fallback returns an unsupported/error path.

## Dependencies
Uses libbpf program-info APIs, `test_progs.h`, LLVM C disassembler/target APIs when available, and `jit_disasm_helpers.h`.

## Integration points
Enables tests to compare generated native code or check JIT properties.

## Risks
Depends on kernel JIT exposure permissions, LLVM availability, target architecture support, and sufficient output buffer size.

## Test/build signals
Success returns disassembled text for a loaded program fd; builds without LLVM should expose the fallback behavior expected by tests.
