# Research: sources/gcc/libitm/config/arm/hwcap.h

## Purpose
Defines the ARM hardware-capability bit constants that libitm uses to interpret `AT_HWCAP` and decide which optional register banks need preservation in transactional setjmp/longjmp assembly.

## Important APIs/Data Structures
The file is a flat set of `HWCAP_ARM_*` constants such as `HWCAP_ARM_VFP`, `HWCAP_ARM_IWMMXT`, `HWCAP_ARM_NEON`, and related ISA flags. There are no functions or structs.

## Control Flow
There is no control flow in the header; it is a constant table. Runtime logic in `hwcap.cc` and `sjlj.S` reads these flags to branch on save/restore behavior.

## Dependencies
The constants are documented as matching the kernel’s `<asm/procinfo.h>`. `config/arm/hwcap.cc` and `config/arm/sjlj.S` are the direct consumers.

## Integration Points
This header bridges Linux kernel capability encoding to libitm’s ARM context-save code. It affects whether the jump buffer actually contains valid VFP or iWMMXt content after a transactional abort.

## Risks
The mapping must stay aligned with kernel definitions; stale constants would make runtime detection silently wrong. Since the flags are only meaningful with the matching assembly, errors are easy to miss in builds that do not exercise those optional register classes.

## Test/Build Signals
Build signals are minimal because these are just constants. Runtime validation comes from ARM systems where assembly save/restore paths for VFP or iWMMXt are actually taken.
