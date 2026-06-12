# Research: sources/linux/tools/include/uapi/asm-generic/mman.h

## Purpose

`asm-generic/mman.h` adds generic architecture memory-mapping flags on top of common mman constants.

## Important APIs and Data Structures

Important macros include `MAP_GROWSDOWN`, `MAP_DENYWRITE`, `MAP_EXECUTABLE`, `MAP_LOCKED`, `MAP_NORESERVE`, `MCL_CURRENT`, `MCL_FUTURE`, `MCL_ONFAULT`, and shadow-stack setup flags.

## Control Flow

There is no runtime flow. The header contributes preprocessor constants.

## Dependencies

It includes `<asm-generic/mman-common-tools.h>`, which itself includes common mman constants.

## Integration Points

nolibc and tools use this generic header where architecture-specific mman constants are not required.

## Risks

Mapping flag values are ABI and must stay synchronized with the kernel. Architecture-specific headers may need different values or extra constants.

## Test and Build Signals

Signals include mmap/mlock compile and runtime tests, generic UAPI include tests, and validation against architecture-specific mman headers where applicable.
