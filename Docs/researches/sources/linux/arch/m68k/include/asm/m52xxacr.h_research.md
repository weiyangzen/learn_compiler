# Research: sources/linux/arch/m68k/include/asm/m52xxacr.h

## Purpose
Defines cache-control and access-control register bitfields plus default cache policy macros for ColdFire version 2 cores.

## Important APIs/Data Structures
- Publishes CACR flags such as `CACR_CENB`, `CACR_CINV`, `CACR_DISI`, and `CACR_DISD`.
- Publishes ACR flags like `ACR_ENABLE`, `ACR_ANY`, `ACR_CDIS`, and `ACR_BWE`.
- Derives policy macros including `CACHE_TYPE`, `CACHE_INIT`, `CACHE_MODE`, `CACHE_INVALIDATE`, and `ACR0_MODE`.

## Control Flow
- Entirely compile-time configuration logic: `CONFIG_CACHE_I`, `CONFIG_CACHE_D`, and `CONFIG_CACHE_BOTH` choose the cache split and invalidation behavior.

## Dependencies
- Sensitive to cache Kconfig options and `CONFIG_RAMBASE`.

## Integration Points
- Included by multiple ColdFire SIM headers and by low-level cache/MMU initialization code.
- Provides the canonical register bit encodings that boot assembly or early C setup writes into CACR/ACR hardware.

## Risks
- Incorrect cache-mode composition can create subtle coherency or execution failures very early in boot.
- The file documents family differences, but still tries to unify them under one interface, which can hide per-chip edge cases.

## Test/Build Signals
- Build signal is successful compilation under all cache configuration combinations.
- Runtime validation includes safe early boot, instruction fetch stability, and data-cache correctness with the selected cache split.
