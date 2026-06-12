# Research: sources/llvm-project/lldb/test/API/linux/aarch64/tls_registers/main.c

## Purpose
Inferior or fixture source for thread-local storage register handling. It creates the target-side symbols, state, memory layout, registers, crash, or bundle contents consumed by the corresponding LLDB API test.

## Important APIs/Data Structures
File size: 68 lines. C/C++/assembly-visible functions: get_tpidr, get_tpidr2, set_tpidr, set_tpidr2, expr_func, main.

## Control Flow
Runtime starts at `main` when present, initializes the fixture state, and either stops at source markers, calls helper functions, triggers a signal/crash, loads a library, or exits with a known value. Key functions in flow: get_tpidr, get_tpidr2, set_tpidr, set_tpidr2, expr_func, main. Notable source markers/comments: include <stdbool.h>, include <stdint.h>, S3_3_C13_C0_5 means tpidr2, and will work with older tools., Accessing this on a core without it produces SIGILL. Only do this if, requested., Set break point at this line..

## Dependencies
C/C++ includes: stdbool.h, stdint.h; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support.

## Integration Points
Same-directory listed companions: Makefile, TestAArch64LinuxTLSRegisters.py. It provides symbols, source markers, register/memory state, packaging inputs, or generated artifacts that the associated test driver consumes.

## Risks
source marker text and line placement are part of the test contract; inline/handwritten assembly is sensitive to assembler, architecture, and optimization details.

## Test/Build Signals
compilation/link success through the local Makefile; normal exit status 0 is expected unless the test intentionally stops or crashes earlier; intentional signal/crash behavior is part of validation.
