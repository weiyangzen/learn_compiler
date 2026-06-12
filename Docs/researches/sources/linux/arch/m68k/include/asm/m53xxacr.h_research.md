# Research: sources/linux/arch/m68k/include/asm/m53xxacr.h

## Purpose
Provides cache and access-control register bit definitions plus default cache/ACR policy macros for ColdFire version 3 cores such as M5307 and related M53xx parts.

## Important APIs/Data Structures
- Defines CACR flags for enable, store buffer, cache invalidate, write-protect, separate user stack pointer, and cache mode selection.
- Defines ACR addressing and cache-mode flags, then derives `CACHE_MODE`, `CACHE_INIT`, `ACR0_MODE`, and related policy macros depending on MMU/cache configuration.

## Control Flow
- Compile-time configuration chooses copyback versus writethrough cache policy and whether `CACR_EUSP` is included.
- The header emits different default ACR patterns based on `CONFIG_M5307`, `CONFIG_M53xx`, `CONFIG_COLDFIRE_SW_A7`, and `CONFIG_CACHE_COPYBACK`.

## Dependencies
- Depends on Kconfig selections and `CONFIG_RAMBASE`.

## Integration Points
- Included by M5307 and M53xx SIM headers and consumed during low-level cache/MMU setup.

## Risks
- Early-boot cache configuration is unforgiving; bad defaults can break exception handling or memory visibility before diagnostics work.
- The file is shared by multiple version 3 core variants, so assumptions about EUSP or cache topology must remain accurate across them.

## Test/Build Signals
- Build signal is successful compilation across relevant ColdFire targets and cache-policy combinations.
- Runtime validation should cover early boot, cache invalidation, and memory accesses under the chosen ACR/CACR settings.
