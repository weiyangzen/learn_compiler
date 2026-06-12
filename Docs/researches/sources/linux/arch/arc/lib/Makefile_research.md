# Research: sources/linux/arch/arc/lib/Makefile

## Purpose
Selects ARC architecture-specific optimized libc-style routines for inclusion in the kernel build, with variants chosen by ISA generation and unaligned-access policy.

## Important APIs/Data Structures
- `lib-y` and `lib-$(CONFIG_...)` lists are the only exported build data.
- The file distinguishes ARC700/ARCompact implementations from ARCv2/HS implementations.

## Control Flow
- Always builds `strchr-700.o`, `strcpy-700.o`, `strlen.o`, and `memcmp.o`.
- Adds `memcpy-700.o`, `memset.o`, and `strcmp.o` for `CONFIG_ISA_ARCOMPACT`.
- Adds `memset-archs.o` and `strcmp-archs.o` for `CONFIG_ISA_ARCV2`.
- Chooses between aligned-safe and unaligned-enabled ARCv2 `memcpy` implementations based on `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS`.

## Dependencies
- Depends on ISA config knobs and the presence of matching assembly sources.
- Participates in the generic kernel lib build through Kbuild `lib-y`.

## Integration Points
- Determines which low-level memory/string primitives back generic kernel calls on ARC.
- The unaligned `memcpy` selection must stay consistent with hardware capability and policy.

## Risks
- Wrong config selection can pick code that assumes unsupported unaligned accesses or wrong pipeline/cache characteristics.
- The file is tiny but build-policy mistakes here affect broad kernel behavior and performance.

## Test/Build Signals
- Build signal is the produced object set for a given ARC config.
- Runtime signals include correct behavior and performance of core string/memory primitives.
