# Research: sources/linux/include/uapi/linux/libc-compat.h

## Purpose
This header coordinates Linux UAPI definitions with userspace C library headers so that duplicate networking and xattr structs, enums, and macros are either emitted or suppressed according to include order.

## Important APIs/data structures
- The exported contract is a collection of `__UAPI_DEF_*` macros such as `__UAPI_DEF_IF_IFREQ`, `__UAPI_DEF_IF_NET_DEVICE_FLAGS`, `__UAPI_DEF_IN_ADDR`, `__UAPI_DEF_SOCKADDR_IN6`, and `__UAPI_DEF_XATTR`.
- When glibc and specific libc guards are already visible, selected Linux definitions are suppressed by setting guards to `0`.
- When Linux headers are included first, or when no supported libc is detected, the guards default to `1` unless an unsupported libc has already provided an override.

## Control flow
A conflicting UAPI header includes this file early, then wraps definitions in `#if __UAPI_DEF_FOO`. If libc came first, the Linux header avoids redefining libc-owned constructs. If Linux came first, libc can later observe the guard macros and suppress its own duplicates.

## Dependencies
There are no included headers. The logic depends on preprocessor symbols from glibc such as `__GLIBC__`, `_NET_IF_H`, `__USE_MISC`, `_NETINET_IN_H`, `__USE_GNU`, and `_SYS_XATTR_H`.

## Integration points
This file is an infrastructure dependency for UAPI headers that overlap with libc, especially networking headers such as `if.h`, `in.h`, `in6.h`, and xattr declarations.

## Risks
Small preprocessor mistakes can cause duplicate definitions, missing definitions, or ABI-incompatible libc/kernel views. The comments note that this only works when kernel and libc definitions are synchronized; otherwise translation wrappers are required. Include order remains important, and unsupported libcs must be allowed to override defaults.

## Test/build signals
Signals include userspace header compile tests with libc-first and linux-first include orders, glibc feature macro combinations (`__USE_MISC`, `__USE_GNU`), and compile coverage for non-glibc environments that predefine or omit `__UAPI_DEF_*`.
