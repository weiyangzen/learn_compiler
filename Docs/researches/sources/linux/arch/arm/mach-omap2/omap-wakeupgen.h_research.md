# Research: sources/linux/arch/arm/mach-omap2/omap-wakeupgen.h

## Purpose
Declares the WakeupGen register layout shared by SMP, hotplug, and wakeupgen irqchip code, and exposes two small helper interfaces.

## Important APIs/Data Structures
- Register offsets for control, per-CPU enable banks, AuxCoreBoot registers, AMBA interface mode, and PTM sync controls.
- `void __iomem *omap_get_wakeupgen_base(void)`
- `int omap_secure_apis_support(void)`

## Control Flow
Header only. Runtime logic lives in `omap-wakeupgen.c`; this file provides the offsets and prototypes that other modules use to read or update WakeupGen state.

## Dependencies
- Consumers must already have `__iomem` available from Linux IO headers.

## Integration Points
- Included by `omap-smp.c`, `omap-hotplug.c`, and `omap4-common.c`.
- Serves as the shared contract for direct AuxCoreBoot register access when secure APIs are unavailable.

## Risks
- Offset mistakes here would propagate to multiple subsystems at once.
- The header exposes low-level registers broadly, which makes it easy for unrelated code to bypass `omap-wakeupgen.c` state management.

## Test/Build Signals
- Header-only with no local diagnostics.
- Build success and hardware behavior of SMP/wakeup flows are the indirect validation signals.
