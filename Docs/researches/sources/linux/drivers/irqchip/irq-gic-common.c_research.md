# Research: sources/linux/drivers/irqchip/irq-gic-common.c

## Purpose
`irq-gic-common.c` provides shared ARM GIC helper routines used by GIC front-end drivers. It covers quirk activation, distributor interrupt configuration, and CPU/private interrupt initialization.

## Important APIs/Data Structures
- `struct gic_quirk` comes from the private header and describes IIDR or OF-based workarounds.
- `gic_enable_of_quirks()` activates quirks based on compatible strings or boolean properties.
- `gic_enable_quirks()` activates quirks based on IIDR/mask matching.
- `gic_configure_irq()` updates edge/level bits in GIC configuration registers.
- `gic_dist_config()` and `gic_cpu_config()` initialize distributor priority and enable state.

## Control Flow
GIC drivers call quirk helpers during probe with a table and driver data; matching entries invoke their `init()` callback and log enabled workarounds. Type changes call `gic_configure_irq()`, which serializes register updates and verifies writes. Distributor and CPU config helpers iterate SPI or PPI/SGI ranges to set level defaults, priorities, deactivate, and disable interrupts.

## Dependencies
The file depends on ARM GIC register definitions, OF matching, MMIO access, raw spinlocks, and common IRQ type constants.

## Integration Points
Used by ARM GIC drivers such as GICv2 and GICv3 support code. Its private header exposes the helper declarations to other irqchip files.

## Risks
`gic_configure_irq()` can fail when hardware or security state prevents writes; callers must treat `-EINVAL` carefully. Shared locking serializes all configuration changes. Quirk matching order matters because every matching entry can run.

## Test/Build Signals
Build signal is successful linkage of GIC drivers using these exported helpers. Runtime signals include workaround log lines, correct default SPI/PPI priorities, and successful trigger-type changes.
