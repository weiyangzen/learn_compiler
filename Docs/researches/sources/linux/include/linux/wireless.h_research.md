# Research: sources/linux/include/linux/wireless.h

## Purpose
This header wraps UAPI wireless extensions and defines compat-mode event structures and size constants for 32-bit userspace compatibility.

## Important APIs/data structures
- It includes `uapi/linux/wireless.h`, which contains the primary wireless extension definitions.
- Under `CONFIG_COMPAT`, `struct compat_iw_point` stores a compat pointer, length, and flags.
- `struct __compat_iw_event` stores event length, command, and a union containing a compat pointer or flexible byte view used for bounds checking.
- Compat length/offset macros define event sizes for char, uint, frequency, parameter, address, quality, and point events.

## Control flow
There is no runtime control flow in the header. Compile-time compat definitions are used by wireless extension event translation code when serving 32-bit userspace on a 64-bit kernel.

## Dependencies
The header depends on UAPI wireless definitions, and under `CONFIG_COMPAT` on `linux/compat.h`, `IFNAMSIZ`, wireless event structs, `offsetof()`, and flexible-array helpers.

## Integration points
Legacy wireless extension ioctl/event handling includes this header to bridge native kernel structures and compat userspace layouts.

## Risks
Compat event size constants are ABI-sensitive. Incorrect pointer offsets or lengths can break 32-bit wireless tools or lead to unsafe copies. The flexible byte array exists for runtime bounds checking, so changing it carelessly can affect hardened memcpy checks.

## Test/build signals
Build with and without `CONFIG_COMPAT`. Runtime signals include 32-bit wireless extension tools receiving correctly sized events and native builds preserving UAPI wireless include compatibility.
