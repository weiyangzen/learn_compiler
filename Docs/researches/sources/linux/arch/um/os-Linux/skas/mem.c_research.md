# Research: sources/linux/arch/um/os-Linux/skas/mem.c

## Purpose
- Queues mmap and munmap requests into the syscall stub and flushes them into the traced SKAS helper.

## Important APIs/Data Structures
- Notable file-scope state: `static unsigned long syscall_regs[MAX_REG_NR];`.

## Control Flow
- `syscall_stub_alloc()` reserves entries in the mm-local stub syscall ring, `map()`/`unmap()` append requests, and `syscall_stub_flush()` asks the traced helper to execute the queued work.
- `get_stub_fd()` maintains the compact per-request fd table that the in-stub syscall handler understands.

## Dependencies
- Direct includes reference: `<stddef.h>`, `<unistd.h>`, `<errno.h>`, `<string.h>`, `<sys/mman.h>`, `<init.h>`, `<as-layout.h>`, `<mm_id.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- Integrates directly with traced helper processes, syscall stubs, and mm context bookkeeping used by SKAS mode.

## Risks
- Ptrace ABI assumptions are brittle across host architectures and kernel versions; a small register-layout mismatch can break startup or syscall handling.

## Test/Build Signals
- The file is 284 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
