# Research: sources/linux/arch/loongarch/kernel/image-vars.h

## Purpose
Defines linker-visible variables that describe the built LoongArch kernel image size and entry metadata.

## Important APIs/Data Structures
Notable macros/constants: `__LOONGARCH_KERNEL_IMAGE_VARS_H`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function. Behavior changes materially under configuration guards such as `CONFIG_EFI_STUB`, `CONFIG_EFI_EARLYCON`, `CONFIG_SYSFB`.

## Dependencies
The file has no direct `#include` dependencies; its semantics are mostly encoded in build variables or pure assembly/linker syntax. Important configuration gates are `CONFIG_EFI_STUB`, `CONFIG_EFI_EARLYCON`, `CONFIG_SYSFB`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_EFI_STUB`, `CONFIG_EFI_EARLYCON`, `CONFIG_SYSFB`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
