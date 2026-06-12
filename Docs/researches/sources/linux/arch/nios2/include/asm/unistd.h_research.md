# Research: sources/linux/arch/nios2/include/asm/unistd.h

## Purpose
This header provides syscall number export and generated syscall wiring for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_UNISTD_H`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SET_GET_RLIMIT`.
- The file is built around dependencies from `<uapi/asm/unistd.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<uapi/asm/unistd.h>`.

## Integration Points
- This header integrates with the surrounding Nios II kernel sources through direct inclusion.

## Risks
- The file contributes userspace-visible ABI rules, so incompatible edits would break debuggers, loaders, or binaries built against the old contract.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `__ASM_UNISTD_H`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SET_GET_RLIMIT` without needing fallback generic definitions.
- Userspace-facing validation comes from successful header export and ABI consumers such as debuggers, signal delivery, or syscall entry remaining aligned.
