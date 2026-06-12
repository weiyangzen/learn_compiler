# Research: sources/linux/arch/powerpc/platforms/embedded6xx/usbgecko_udbg.h

## Purpose
Declares the USB Gecko debug-console initialization hooks and provides a no-op stub when the feature is disabled. It lets board files call the same API regardless of configuration.

## Important APIs/Data Structures
Declares `ug_udbg_init()` and `udbg_init_usbgecko()`, with a static inline empty `ug_udbg_init()` fallback when `CONFIG_USBGECKO_UDBG` is not enabled. The file is interface-only and contains no runtime data structures.

## Control Flow
Compile-time preprocessor logic selects whether callers get real declarations or a no-op inline for late init. This keeps board-level control flow simple, because `gamecube.c` can unconditionally call `ug_udbg_init()` without sprinkling configuration checks.

## Dependencies
Depends on the implementation in `usbgecko_udbg.c` when enabled and on standard init annotation visibility. The header also assumes the board code wants one stable API for both enabled and disabled builds.

## Integration Points
Included by GameCube support and by any early-debug path that wants to request USB Gecko console bring-up. It is the configuration abstraction boundary for that optional debug facility.

## Risks
The no-op inline can make missing console support look like a runtime issue rather than a compile-time one if configuration is wrong. Otherwise, risk is limited to declaration drift against the implementation.

## Test/Build Signals
Build signal is that both enabled and disabled configurations compile cleanly. Runtime signal in enabled builds is working early console initialization; in disabled builds, the board should still boot cleanly with the no-op stub.
