# Research: sources/linux/arch/powerpc/sysdev/xics/icp-opal.c

## Purpose
Implements an XICS presentation-controller fallback backed by OPAL firmware services, mainly for PowerNV systems that expose XICS semantics through OPAL rather than native MMIO.

## Important APIs/Data Structures
The key API is `icp_opal_init()`, which installs `icp_opal_ops`. Important helpers are `icp_opal_get_irq()`, `icp_opal_eoi()`, `icp_opal_set_cpu_priority()`, `icp_opal_cause_ipi()`, and `icp_opal_flush_interrupt()`.

## Control Flow
Initialization checks for an `ibm,opal-intc` node and then selects the backend. Runtime IRQ fetch first checks for a KVM-latched interrupt, then calls `opal_int_get_xirr()`, filters spurious vectors, maps known ones through `xics_host`, and masks/EOIs unknown ones. EOI uses `opal_int_eoi()` and forces external interrupt replay when OPAL indicates more pending work. CPU-priority changes are normalized because OPAL XIVE cannot represent the "IPI only" priority level expected by some XICS callers.

## Dependencies
Depends on OPAL interrupt services, KVM PowerPC hooks, SMP/IPI helpers, and the common XICS core.

## Integration Points
This backend fills the `icp_ops` slot for PowerNV-style firmware environments and is paired with the OPAL ICS backend when `xics_init()` walks its fallback chain.

## Risks
The file documents a semantic mismatch between XICS priority expectations and OPAL capabilities, so `xics_migrate_irqs_away()` and similar paths rely on a best-effort approximation. Replay handling is also firmware-dependent.

## Test/Build Signals
There are no self-tests. Runtime signals are the `XICS: Using OPAL ICP fallbacks` message and stable interrupt/IPI behavior on OPAL-backed systems.
