# Research: sources/linux/include/linux/kernel-page-flags.h

## Purpose
`kernel-page-flags.h` extends UAPI page-flag numbers with kernel-hacking assistance flags for page introspection.

## Important APIs and Data Structures
The header includes `uapi/linux/kernel-page-flags.h` and defines extra flags such as `KPF_RESERVED`, `KPF_MLOCKED`, `KPF_OWNER_2`, `KPF_PRIVATE`, `KPF_PRIVATE_2`, `KPF_OWNER_PRIVATE`, `KPF_ARCH`, `KPF_SOFTDIRTY`, `KPF_ARCH_2`, and `KPF_ARCH_3`.

## Control Flow
There is no executable flow. Producers and readers of page-flag information use these numeric bit positions.

## Dependencies
It depends on the UAPI kernel page flags header for base definitions.

## Integration Points
`/proc/kpageflags`, memory debugging tools, and page owner/architecture-specific flag reporting can use these definitions.

## Risks
The comment states these are hacking aids and subject to change. Userspace should not rely on these kernel-only extensions as stable ABI unless exposed through documented interfaces.

## Test/Build Signals
Build signals come from memory introspection code. Runtime signals include correct bit reporting in page flag dumps and architecture-specific page state diagnostics.
