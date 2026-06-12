# Research: sources/linux/include/linux/syscalls_api.h

## Purpose
This header is a thin compatibility or API include for syscall declarations. It simply includes `linux/syscalls.h`.

## Important APIs/Data Structures
It defines no independent APIs or data structures. Consumers receive the syscall macro machinery, prototypes, tracing metadata definitions, and `ksys_*` declarations from `syscalls.h`.

## Control Flow
There is no runtime control flow. Preprocessing delegates completely to `linux/syscalls.h`.

## Dependencies
The only direct dependency is `linux/syscalls.h`; all other dependencies are inherited from that header.

## Integration Points
It provides an alternate include path for code wanting syscall API declarations while keeping the implementation centralized in `syscalls.h`.

## Risks
The risks are inherited from `syscalls.h`: direct `sys_*` calls from kernel code are discouraged, and macro behavior depends on architecture and tracing configuration. This wrapper itself can only become risky if it diverges from the canonical syscall header.

## Test/Build Signals
The primary build signal is successful compilation of code that includes `linux/syscalls_api.h` and uses syscall declarations. A simple include test should expose the same declarations as `linux/syscalls.h`.
