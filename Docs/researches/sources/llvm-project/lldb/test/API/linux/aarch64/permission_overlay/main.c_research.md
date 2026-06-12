# Research: sources/llvm-project/lldb/test/API/linux/aarch64/permission_overlay/main.c

## Purpose
Inferior or fixture source for AArch64 Permission Overlay / protection-key support. It creates the target-side symbols, state, memory layout, registers, crash, or bundle contents consumed by the corresponding LLDB API test.

## Important APIs/Data Structures
File size: 129 lines. C/C++/assembly-visible functions: por_el0_read, por_el0_write, pkey_alloc_syscall, pkey_free_syscall, pkey_mprotect_syscall, set_perm, cause_write_fault, expr_function, main macros/constants: NUM_KEYS.

## Control Flow
Runtime starts at `main` when present, initializes the fixture state, and either stops at source markers, calls helper functions, triggers a signal/crash, loads a library, or exits with a known value. Key functions in flow: por_el0_read, por_el0_write, pkey_alloc_syscall, pkey_free_syscall, pkey_mprotect_syscall, set_perm, cause_write_fault, expr_function. Notable source markers/comments: include <stdint.h>, include <stdlib.h>, include <string.h>, include <sys/mman.h>, include <sys/syscall.h>, include <unistd.h>.

## Dependencies
C/C++ includes: stdint.h, stdlib.h, string.h, sys/mman.h, sys/syscall.h, unistd.h, linux/unistd.h; Linux platform behavior; AArch64 target support; pointer authentication / arm64e support.

## Integration Points
Same-directory listed companions: Makefile, TestAArch64LinuxPOE.py. It provides symbols, source markers, register/memory state, packaging inputs, or generated artifacts that the associated test driver consumes.

## Risks
exact LLDB command output and diagnostic text are asserted; source marker text and line placement are part of the test contract; kernel memory-management feature availability affects runtime behavior; inline/handwritten assembly is sensitive to assembler, architecture, and optimization details.

## Test/Build Signals
compilation/link success through the local Makefile; normal exit status 0 is expected unless the test intentionally stops or crashes earlier.
