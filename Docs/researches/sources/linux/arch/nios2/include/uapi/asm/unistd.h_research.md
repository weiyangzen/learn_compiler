# Research: sources/linux/arch/nios2/include/uapi/asm/unistd.h

## Purpose
This header provides syscall number export and generated syscall wiring for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- The file is built around dependencies from `<asm/unistd_32.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm/unistd_32.h>`.

## Integration Points
- This UAPI file is part of the Nios II userspace ABI surface exported by `sources/linux/arch/nios2/include/uapi/asm/Kbuild`.
- Kernel-side signal, ptrace, module, and syscall code in `sources/linux/arch/nios2/kernel/` must stay consistent with these layouts and numbers.

## Risks
- The file contributes userspace-visible ABI rules, so incompatible edits would break debuggers, loaders, or binaries built against the old contract.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Userspace-facing validation comes from successful header export and ABI consumers such as debuggers, signal delivery, or syscall entry remaining aligned.
