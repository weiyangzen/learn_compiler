# Research: sources/linux/arch/arm/mach-omap1/ams-delta-fiq.h

## Purpose
This header centralizes machine-local constants, macros, and declarations used by the `mach-omap1` platform code. It provides compile-time contracts for address maps, register layouts, helper APIs, or inter-file interfaces rather than executing runtime logic by itself.

## Important APIs/Data Structures
- Key local interfaces: data structures `struct platform_device *pdev);`; macros/constants `__AMS_DELTA_FIQ_H`, `INT_DEFERRED_FIQ`, `DEFERRED_FIQ_IH_BASE`, `DEFERRED_FIQ_IH_BASE`
- External APIs surfaced by includes: `"irqs.h"`

## Control Flow
There is no direct runtime flow in this header. Runtime behavior appears when other machine files include these macros or prototypes and then use them to access registers, branch to helpers, or share data contracts.

## Dependencies
Direct dependencies visible in this file include `"irqs.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Its integration point is mainly as a local include or compilation unit for the surrounding machine directory.

## Risks
Because the file defines shared constants and declarations, the main risks are stale register offsets, mismatched macro semantics between C and assembly users, and hidden coupling that propagates breakage across multiple machine files.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
