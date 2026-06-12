# Research: sources/linux/arch/parisc/include/uapi/asm/Kbuild

## Purpose
Tells UAPI header generation to emit the PA-RISC 32-bit and 64-bit syscall number tables.

## Important APIs/Data Structures
The file is mostly declarative and exposes its contract through compile-time guards and constants rather than callable interfaces.

## Control Flow
The build flow is just Kbuild metadata: when userspace syscall headers are generated, this file queues `unistd_32.h` and `unistd_64.h` as derived outputs.

## Dependencies
The file mainly depends on the surrounding PA-RISC user ABI remaining stable and, where applicable, on generic UAPI headers that complete the type or constant set.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
The clearest build signal is successful generation of both `unistd_32.h` and `unistd_64.h` during header export or kernel build prep. There is no runtime signal because this file is pure Kbuild metadata.
