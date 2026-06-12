# Research: sources/linux/tools/testing/selftests/powerpc/alignment/alignment_handler.c

## Purpose
Stress-tests the kernel alignment exception handler for many PowerPC load/store forms, including scalar, floating-point, VMX/VSX, and prefixed instructions.

## Important APIs/Data Structures
Uses generated inline-assembly test functions from `TEST`/`TESTP` macros, global config such as `bufsize`, `debug`, `testing`, `prefixes_enabled`, `cipath`, and helpers `preload_data`, `test_memcpy`, `test_memcmp`, `do_test`, signal recovery, and option parsing.

## Control Flow
`main` parses options, allocates/mmap maps test buffers or the CI device path, installs a SIGBUS/SIGSEGV handler, probes prefixed instruction support, then runs a matrix of generated load/store tests that compare copied data around unaligned offsets.

## Dependencies
Depends on PowerPC instruction encodings from `instructions.h`, the local selftest harness in `utils.h`, signal handling, mmap/open APIs, and CPU support for the tested instruction classes.

## Integration Points
Integrated with the alignment suite to validate userspace-visible behavior of kernel fixups for unaligned accesses.

## Risks
Instruction availability and prefixed support vary by CPU. A bad signal recovery path can make one test contaminate later tests. Device-backed CI mode depends on `/dev/fb0` or an explicitly supplied path.

## Test/Build Signals
Passing output is a successful harness run. Failures show mismatched copied bytes, unexpected signals, unsupported instruction handling, or option/setup errors.
