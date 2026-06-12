# Research: sources/linux/drivers/irqchip/irq-gic-common.h

## Purpose
`irq-gic-common.h` declares private shared interfaces for ARM GIC irqchip drivers. It exposes the quirk descriptor, common configuration helpers, and redistributor flag constants used by related GIC implementation files.

## Important APIs/Data Structures
- `struct gic_quirk` describes a workaround by description, compatible/property match, callback, IIDR, and mask.
- `gic_configure_irq()` programs interrupt edge/level type bits.
- `gic_dist_config()` and `gic_cpu_config()` initialize distributor and private interrupt state.
- `gic_enable_quirks()` and `gic_enable_of_quirks()` run matching workaround callbacks.
- `RDIST_FLAGS_*` constants document shared redistributor behavior flags.

## Control Flow
Implementation files include this header, define quirk tables, call the enable helpers during probe, and call configuration helpers during controller or IRQ setup. The header itself has no runtime logic.

## Dependencies
The header depends on OF, irqdomain, MSI types, and public ARM GIC common definitions.

## Integration Points
It links `irq-gic-common.c` with the broader GIC driver set and provides shared constants for GICv3 redistributor state.

## Risks
Because this is a private interface, structure or prototype changes require coordinated updates across GIC files. The RDIST flag values are bit-level ABI inside the driver family.

## Test/Build Signals
Build validation comes from all GIC files compiling against these prototypes. Runtime validation is indirect through GIC initialization, quirk activation, and redistributor behavior.
