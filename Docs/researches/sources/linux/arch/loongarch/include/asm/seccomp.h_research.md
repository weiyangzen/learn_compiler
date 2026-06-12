# Research: sources/linux/arch/loongarch/include/asm/seccomp.h

## Purpose
Connects seccomp to the LoongArch syscall ABI by exposing the arch-specific syscall number accessor used during filter evaluation.

## Important APIs/Data Structures
The file is mostly declarative; its main API is the set of constants, build variables, or layout definitions in the file body.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function. Behavior changes materially under configuration guards such as `CONFIG_32BIT`.

## Dependencies
Direct dependencies visible in this file include `asm/unistd.h`, `asm-generic/seccomp.h`. Important configuration gates are `CONFIG_32BIT`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_32BIT`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
