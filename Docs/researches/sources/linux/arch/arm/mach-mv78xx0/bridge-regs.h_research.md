# Research: sources/linux/arch/arm/mach-mv78xx0/bridge-regs.h

## Purpose
This header centralizes machine-local constants, macros, and declarations used by the `mach-mv78xx0` platform code. It provides compile-time contracts for address maps, register layouts, helper APIs, or inter-file interfaces rather than executing runtime logic by itself.

## Important APIs/Data Structures
- Key local interfaces: macros/constants `__ASM_ARCH_BRIDGE_REGS_H`, `CPU_CONTROL`, `L2_WRITETHROUGH`, `RSTOUTn_MASK`, `RSTOUTn_MASK_PHYS`, `SOFT_RESET_OUT_EN`, `SYSTEM_SOFT_RESET`, `SOFT_RESET`
- External APIs surfaced by includes: `"mv78xx0.h"`

## Control Flow
There is no direct runtime flow in this header. Runtime behavior appears when other machine files include these macros or prototypes and then use them to access registers, branch to helpers, or share data contracts.

## Dependencies
Direct dependencies visible in this file include `"mv78xx0.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Its integration point is mainly as a local include or compilation unit for the surrounding machine directory.

## Risks
Because the file defines shared constants and declarations, the main risks are stale register offsets, mismatched macro semantics between C and assembly users, and hidden coupling that propagates breakage across multiple machine files.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
