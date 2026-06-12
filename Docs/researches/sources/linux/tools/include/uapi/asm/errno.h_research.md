# Research: sources/linux/tools/include/uapi/asm/errno.h

## Purpose

`uapi/asm/errno.h` forwards errno definitions to architecture-specific UAPI headers where Linux ABIs differ, otherwise to generic errno definitions.

## Important APIs and Data Structures

The exported API is the full `E*` errno macro namespace from the selected architecture or generic header.

## Control Flow

Preprocessor branches include x86, powerpc, sparc, alpha, mips, or parisc errno headers for matching targets and `<asm-generic/errno.h>` otherwise.

## Dependencies

The header depends on architecture errno UAPI headers and the generic errno header.

## Integration Points

nolibc `errno.h`, tools, and Linux UAPI consumers include this path to get target-correct errno values.

## Risks

Some architectures have historical errno numbering differences. Falling back incorrectly can make syscall failure handling report wrong errors.

## Test and Build Signals

Signals include preprocessing checks on architecture targets, syscall failure tests for architecture-specific errno values, and generic fallback builds.
