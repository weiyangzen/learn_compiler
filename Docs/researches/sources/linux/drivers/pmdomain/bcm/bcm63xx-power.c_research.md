# Research: sources/linux/drivers/pmdomain/bcm/bcm63xx-power.c

## Purpose
`bcm63xx-power.c` implements a generic PM-domain provider for BCM6318, BCM6328, BCM6362, and BCM63268 power-controller registers.

## Important APIs/Data Structures
`struct bcm63xx_power` stores the MMIO base, spinlock, per-domain devices, and onecell data. `struct bcm63xx_power_dev` wraps a `generic_pm_domain`, provider pointer, and bit mask. Static `struct bcm63xx_power_data` tables map names, register bits, and genpd flags for each SoC.

## Control Flow
Probe maps the register, gets the SoC table from match data, computes the onecell size from the maximum bit index, allocates domain state, reads the current on/off state for each domain, initializes genpd with that state, stores each pointer at its bit index, initializes the spinlock, and registers an OF onecell provider. Power on clears the bit; power off sets the bit under spinlock.

## Dependencies
The driver depends on MMIO access, platform resources, OF match data, generic PM-domain APIs, spinlocks, and BCM63xx dt-binding power IDs.

## Integration Points
Device-tree compatibles select the SoC table. Consumers use onecell indexes matching the dt-binding bit IDs. Always-on flags protect core supplies or CPU/peripheral domains.

## Risks
The register uses inverted logic where a set bit means powered off; mistakes invert power behavior. `bcm63xx_power_get_state()` returns `-EINVAL` for zero masks, so bit 0 domains would be problematic if ever added with `BIT(0)` represented incorrectly by a zero mask. The onecell array is sparse by bit index, while domain storage is dense by table order. Raw read/write access assumes the register endianness matches CPU expectations.

## Test/Build Signals
Build with `CONFIG_BCM63XX_POWER`. Runtime tests should verify initial state detection, bit set/clear behavior, sparse onecell index mapping, always-on domains remaining active, and provider registration for all supported compatibles.
