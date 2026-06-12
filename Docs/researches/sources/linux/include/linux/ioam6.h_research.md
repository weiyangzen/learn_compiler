# Research: sources/linux/include/linux/ioam6.h

## Purpose
This header is the kernel include wrapper for IPv6 IOAM core UAPI definitions. It exists so kernel code can include `linux/ioam6.h` while the actual public structures and constants are provided by `uapi/linux/ioam6.h`.

## Important APIs/Data Structures
No new kernel-only APIs or structures are defined here. The important content is the inclusion of `<uapi/linux/ioam6.h>` behind the `_LINUX_IOAM6_H` include guard.

## Control Flow
There is no executable control flow. Include processing exposes IOAM6 UAPI definitions to kernel translation units.

## Dependencies
The only dependency is the UAPI IOAM6 header. The file carries GPL-2.0+ licensing and identifies IPv6 IOAM ownership context.

## Integration Points
IPv6 IOAM kernel code can include this wrapper to consume the UAPI contract consistently with other kernel headers. It forms a boundary between kernel-internal include paths and userspace-visible IOAM6 definitions.

## Risks
Because this wrapper adds no validation or compatibility layer, changes in the UAPI header directly affect users. Any additions here should avoid duplicating or diverging from the UAPI source of truth.

## Test/Build Signals
The relevant signal is successful compilation of IOAM6 kernel code that includes this wrapper. UAPI compatibility testing belongs to the included UAPI header and netlink or tunnel users that consume it.
