# Research: sources/linux/arch/alpha/kernel/asm-offsets.c

## Purpose
Emits assembly-visible offsets for thread_info, pt_regs, switch_stack, and machine-vector fields consumed by Alpha assembly sources.

## Important APIs/Data Structures
- Key callable entry points: `foo`.
- Important macros/constants: `COMPILE_OFFSETS`.

## Control Flow
- Primary runtime entry points are `foo`; boot or subsystem code calls these to initialize or service the platform.

## Dependencies
- Includes `linux/types.h`.
- Includes `linux/stddef.h`.
- Includes `linux/sched.h`.
- Includes `linux/ptrace.h`.
- Includes `linux/kbuild.h`.
- Includes `asm/machvec.h`.

## Integration Points
- Its generated constants are consumed by Alpha assembly sources rather than by C call sites.

## Risks
- Much of the behavior is compile-time encoded in macros such as `COMPILE_OFFSETS`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- `asm-offsets.c` is validated indirectly when generated offsets match Alpha assembly consumers during the build.
