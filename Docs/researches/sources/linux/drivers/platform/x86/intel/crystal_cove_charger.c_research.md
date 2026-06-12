# Research: sources/linux/drivers/platform/x86/intel/crystal_cove_charger.c

## Purpose
This driver provides IRQ pass-through for the external charger interrupt of the Bay Trail Crystal Cove PMIC. It does not implement charging policy or a power-supply device; it creates a nested IRQ for a charger driver.

## Important APIs/Data Structures
`struct crystal_cove_charger_data` contains a regmap, parent IRQ, nested charger IRQ, custom `irq_chip`, IRQ domain, and mask state protected by `buslock`. Register constants identify charger IRQ status and mask registers.

## Control Flow
Probe allocates state, gets the parent PMIC regmap and IRQ, creates a one-entry linear IRQ domain, maps hardware IRQ 0 to a nested Linux IRQ, installs mask/unmask callbacks, masks the second-level IRQ, and requests the first-level threaded IRQ. The top-level handler calls `handle_nested_irq()` for the charger IRQ and acknowledges `CHGRIRQ_REG` bit 0.

## Dependencies
The file depends on Intel SoC PMIC MFD state, regmap, IRQ domains, nested threaded IRQ support, and platform IRQ resources.

## Integration Points
It exposes a nested IRQ domain on the parent fwnode with `DOMAIN_BUS_WAKEUP`, allowing a separate charger driver to consume the charger interrupt while this driver handles PMIC level-2 acknowledgment.

## Risks
The hardware has only one nested IRQ, so assumptions about `hwirq` bit 0 are fixed. Mask synchronization relies on the custom irqchip bus lock. If the pass-through driver is missing, charger interrupts may remain unacknowledged at the PMIC level.

## Test/Build Signals
This object is built for `CONFIG_X86_ANDROID_TABLETS` via the Intel Makefile. Runtime signals include a nested IRQ mapping, successful parent IRQ request, and charger IRQ consumers receiving events without repeated unacknowledged interrupts.
