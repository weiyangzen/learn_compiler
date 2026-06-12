# Research: sources/linux/drivers/clk/spacemit/Makefile

## Purpose
Describes how the SpacemiT clock-controller units are assembled from shared and SoC-specific object files in kbuild.

## Important APIs/Data Structures
- `obj-$(CONFIG_SPACEMIT_CCU)` builds `spacemit-ccu.o` from:
  - `ccu_common.o`
  - `ccu_pll.o`
  - `ccu_mix.o`
  - `ccu_ddn.o`
- `obj-$(CONFIG_SPACEMIT_K1_CCU)` adds `spacemit-ccu-k1.o` from `ccu-k1.o`.
- `obj-$(CONFIG_SPACEMIT_K3_CCU)` adds `spacemit-ccu-k3.o` from `ccu-k3.o`.

## Control Flow
This file participates only in build orchestration. If the shared CCU symbol is enabled, the common CCU support library is linked. Enabling K1 or K3 adds a SoC-specific front-end object on top of that shared core.

## Dependencies
- Consumes the Kconfig symbols defined in `spacemit/Kconfig`.
- Implies a shared-core-plus-variant structure for the SpacemiT clock implementation.

## Integration Points
- Integrates with the kernel build system.
- Documents the coarse module split between shared CCU logic and per-SoC wrappers.

## Risks
- An incorrect object split here would cause unresolved symbols or duplicated implementation at link time.
- The file alone cannot enforce that K1/K3 are only built with compatible shared-core APIs; that contract lives in source code.

## Test/Build Signals
- Direct build signal: the object composition rules themselves.
- No tests are present; successful linkage is the relevant validation point.
