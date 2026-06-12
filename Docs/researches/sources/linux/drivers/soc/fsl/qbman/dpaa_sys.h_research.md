# Research: sources/linux/drivers/soc/fsl/qbman/dpaa_sys.h

## Purpose
Defines common DPAA1 system helpers for cache maintenance, ring arithmetic, assertions, portal resource indices, private-memory initialization, memremap attributes, and IRQ affinity.

## Important APIs/Data Structures
Important definitions include `DPAA_PORTAL_CE`, `DPAA_PORTAL_CI`, `dpaa_flush()`, `dpaa_invalidate()`, `dpaa_zero()`, `dpaa_touch_ro()`, `DPAA_ASSERT()`, `dpaa_cyc_diff()`, `DPAA_GENALLOC_OFF`, `QBMAN_MEMREMAP_ATTR`, and `dpaa_set_portal_irq_affinity()`.

## Control Flow
Most helpers are inline. Cache helpers abstract PPC-specific flushing and generic prefetch behavior. IRQ affinity helper validates affinity support, falls back to an online CPU when needed, and calls `irq_set_affinity()`.

## Dependencies
Includes kernel CPU, IRQ, platform, OF, reserved memory, genalloc, cacheflush, IO, and delay headers.

## Integration Points
BMan CCSR, portal, and core API files include this header. It standardizes CE/CI resource indexing and cache/ring operations for DPAA1 portals.

## Risks
Cache helper semantics vary by architecture. `DPAA_ASSERT()` compiles away unless checking is enabled, so production builds rely on callers preserving invariants. `DPAA_GENALLOC_OFF` avoids zero allocations but must be stripped before using BPIDs.

## Test/Build Signals
DPAA1 builds across PPC and ARM/ARM64 validate architecture conditionals. Portal probe tests exercise memremap attributes and IRQ affinity fallback.
