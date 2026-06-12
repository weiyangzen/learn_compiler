# Research: sources/linux/drivers/irqchip/qcom-pdc.c

## Purpose
This file implements Qualcomm's Power Domain Controller interrupt wrapper. It maps GPIO wake interrupts to parent GIC hwirqs, programs PDC polarity/enable registers, and advertises a wakeup-capable hierarchical domain.

## Important APIs/Data Structures
`struct pdc_pin_region` maps child PDC pin ranges to parent hwirq ranges. Global state stores the PDC base, optional previous DRV-region base for X1E, region table/count, hardware version, and quirk flag. `qcom_pdc_gic_chip` forwards parent operations while overriding enable/disable and trigger type programming.

## Control Flow
Probe maps the current PDC region, optionally maps the previous DRV region for `qcom,x1e80100-pdc`, reads the PDC version, finds the parent domain, parses `qcom,pdc-ranges`, disables all mapped PDC interrupts, creates a hierarchical wakeup domain, and marks it as `DOMAIN_BUS_WAKEUP`. Allocation translates two-cell fwspecs, handles `GPIO_NO_WAKE_IRQ`, maps child pins through regions, normalizes parent trigger types, and allocates the parent GIC IRQ.

## Dependencies
The driver depends on OF address/IRQ properties, parent irqdomain hierarchy, Qualcomm IRQ constants, raw spinlocks, MMIO, and GIC-style parent fwspecs.

## Integration Points
It is an IRQCHIP platform driver for `qcom,pdc`. The X1E-specific compatible enables register-write remapping for hardware erratum handling. Downstream GPIO/pinctrl interrupt users consume the wakeup domain.

## Risks
Global singleton state limits multiple independent instances. Incorrect `qcom,pdc-ranges` prevents allocation or misroutes parent hwirqs. Version-specific enable register layout differs before/after PDC 3.2. The file contains a duplicated `.irq_set_irqchip_state` initializer, a local review/build signal.

## Test/Build Signals
Build signals include `IRQCHIP_PLATFORM_DRIVER_BEGIN` and module metadata. Runtime validation should cover PDC version paths, X1E quirk writes, low/falling trigger inversion, pending clear after type changes, and wake-domain allocation.
