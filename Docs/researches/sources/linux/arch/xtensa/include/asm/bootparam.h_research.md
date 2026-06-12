# Research: sources/linux/arch/xtensa/include/asm/bootparam.h

## Purpose
Defines Xtensa boot parameter structures passed from firmware/bootstrap code into the kernel.

## Important APIs/Data Structures
- Important data structures mentioned here include `struct bp_tag`, `struct bp_meminfo`.
- Important macros/constants include `_XTENSA_BOOTPARAM_H`, `BP_VERSION`, `BP_TAG_COMMAND_LINE`, `BP_TAG_INITRD`, `BP_TAG_MEMORY`, `BP_TAG_SERIAL_BAUDRATE`, `BP_TAG_SERIAL_PORT`, `BP_TAG_FDT`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.

## Dependencies
- Dependencies are mostly implicit in the surrounding Xen or Xtensa architecture subset and the toolchain that consumes this file.

## Integration Points
- Integration happens through declarations and constants consumed by adjacent architecture-specific source files.

## Risks
- The main risk is architecture-specific behavior that is difficult to exercise without the matching toolchain, configuration, and hardware or hypervisor environment.

## Test/Build Signals
- Compile-time behavior is steered by local macros such as `_XTENSA_BOOTPARAM_H`, `BP_VERSION`, `BP_TAG_COMMAND_LINE`, `BP_TAG_INITRD`, `BP_TAG_MEMORY`.
