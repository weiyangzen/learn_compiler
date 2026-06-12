# Research: sources/gcc/libsanitizer/include/system/linux/mroute6.h

## Purpose
This wrapper conditionally exposes IPv6 multicast-routing kernel declarations only when the underlying Linux headers are new enough to provide them.

## Important APIs/data structures
- It includes `<linux/version.h>`.
- It only performs `#include_next <linux/mroute6.h>` when `LINUX_VERSION_CODE >= 132634` (Linux 2.6.26).
- The wrapper adds no new declarations of its own.

## Control flow
There is no runtime flow. The file either forwards to the native header or emits nothing beyond the version include.

## Dependencies
The dependency set is minimal: kernel version macros and the native `<linux/mroute6.h>` when available.

## Integration points
It prevents build failures on older systems where IPv6 multicast-routing headers do not exist, allowing shared libsanitizer code to include this path safely.

## Risks
A silent no-op include can hide missing functionality if consumers assume the symbols always exist. The wrapper is therefore safe for portability but can shift feature detection burden onto downstream code.

## Test/build signals
The build signal is version-gated include success. There is no functional logic to test in isolation.
