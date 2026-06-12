# Research: sources/linux/include/linux/ioam6_genl.h

## Purpose
This header is the kernel wrapper for IPv6 IOAM Generic Netlink UAPI definitions. It provides a stable kernel include path for the generic netlink control interface.

## Important APIs/Data Structures
The file defines only an include guard and includes `<uapi/linux/ioam6_genl.h>`. No additional kernel-only structures, functions, or macros are introduced here.

## Control Flow
There is no runtime control flow. The file participates only in preprocessing and type/constant availability.

## Dependencies
The only dependency is the IOAM6 generic netlink UAPI header. The API surface visible through this wrapper is therefore controlled by UAPI definitions.

## Integration Points
IOAM6 generic netlink kernel code includes this wrapper for command, attribute, and family definitions exported to userspace. Userspace ABI expectations are anchored in the included UAPI file.

## Risks
Any mismatch between kernel netlink handling and the UAPI definitions included here would be caught outside this wrapper. Adding kernel-only definitions here could blur the UAPI boundary and should be avoided unless clearly necessary.

## Test/Build Signals
Builds of IOAM6 generic netlink code verify that the wrapper resolves. Functional signals come from generic netlink policy and command tests using the UAPI definitions.
