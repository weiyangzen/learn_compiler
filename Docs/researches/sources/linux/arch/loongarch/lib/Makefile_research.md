# Research: sources/linux/arch/loongarch/lib/Makefile

## Purpose
This Makefile defines which LoongArch-specific library and helper objects are built into the architecture support code and which optional objects are enabled by configuration.

## Important APIs/Data Structures
`lib-y` always includes delay, user-copy, TLB dump, and unaligned helpers. `lib-$(CONFIG_32BIT)` and `lib-$(CONFIG_64BIT)` split byte-swap vs memory/checksum implementations by ABI width. Optional objects are gated by `CONFIG_ARCH_SUPPORTS_INT128` and `CONFIG_FUNCTION_ERROR_INJECTION`.

## Control Flow
At build time the make variables append architecture objects into the generic lib and obj lists. The split between `lib-*` and `obj-*` reflects which files are linked into the core arch library versus standalone optional objects.

## Dependencies
This file depends on the surrounding kernel build system and on the listed source files exporting the expected symbols. The width-dependent split must stay aligned with what the rest of the architecture expects on 32-bit vs 64-bit builds.

## Integration Points
Every source file in this directory is reachable only if this Makefile pulls it into the build. The optional `error-inject.o` also ties the directory into the generic function error-injection framework.

## Risks
Moving a file between `lib-y` and optional lists changes symbol availability globally. Width-dependent mistakes would show up as missing runtime helpers or duplicate generic fallbacks.

## Test/Build Signals
The signal is successful linkage of the arch library and availability of the expected exported symbols such as `memcpy`, `memset`, `__delay`, and `csum_ipv6_magic`.
