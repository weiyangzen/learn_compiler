# Research: sources/gcc/libgo/go/syscall/clone_linux.c

## Purpose
This file implements a Linux-specific raw `clone` syscall wrapper with architecture-aware argument ordering. Its goal is to present a consistent Go-callable entry point despite Linux kernel ABI differences across architectures.

## Important APIs/Data Structures
- Exported function `rawClone(unsigned long flags, void *child_stack, void *ptid, void *ctid, void *regs)` mapped to `syscall.rawClone`
- Uses `syscall(__NR_clone, ...)` for most architectures
- Special SPARC inline assembly path with register-managed syscall conventions and error translation

No custom structs are defined.

## Control Flow
`rawClone` selects an ABI path at compile time:
1. For groups like ARM, AArch64, MIPS, i386, and others, it uses the "CLONE_BACKWARDS" argument order.
2. For s390/cris it uses the "CLONE_BACKWARDS2" order.
3. For microblaze it uses the "CLONE_BACKWARDS3" order.
4. For SPARC it performs inline assembly, translating SPARC’s parent/child return convention into the normal clone contract and setting `errno` on failure.
5. For all other Linux targets it uses the standard syscall argument order.

## Dependencies
- `<errno.h>`
- `<sys/syscall.h>`
- `runtime.h`
- Linux kernel `__NR_clone`
- Architecture preprocessor macros such as `__sparc__`, `__aarch64__`, `__microblaze__`, and others

## Integration Points
- Exported into the Go `syscall` package namespace for low-level thread/process creation helpers.
- Bridges Go code to libc `syscall` while preserving per-architecture kernel calling conventions.
- The SPARC branch integrates more tightly with architecture ABI details than the generic libc-mediated branches.

## Risks
- This code is highly architecture-sensitive; a wrong preprocessor bucket would silently misorder syscall arguments.
- SPARC inline assembly is harder to maintain and review than the generic paths.
- Because it is a raw clone wrapper, misuse by callers can produce process-wide instability.

## Test/Build Signals
- The file name and conditional compilation make the Linux-only scope explicit.
- Extensive architecture switching is a strong signal that correctness here is validated mainly by platform coverage and syscall behavior, not by generic unit tests.
