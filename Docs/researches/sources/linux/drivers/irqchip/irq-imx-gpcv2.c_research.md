# Research: sources/linux/drivers/irqchip/irq-imx-gpcv2.c

## Purpose
This file implements the i.MX GPCv2 interrupt masking and wakeup wrapper around a parent interrupt controller, typically a GIC. It controls GPC IMR registers for run-time masking and suspend wake-source programming.

## Important APIs/Data Structures
`struct gpcv2_irqchip_data` stores the GPC base, wakeup masks, saved masks, wake CPU register offset, and spinlock. `gpcv2_syscore_ops` saves and restores masks around suspend. `gpcv2_irqchip_data_chip` is a hierarchical irqchip that delegates EOI, type, retrigger, and affinity to the parent while overriding mask/unmask/wake.

## Control Flow
OF init validates the parent domain and compatible data, maps registers, creates a hierarchical domain for up to 128 SPIs, masks interrupts on all supported cores, initializes wake masks, applies a GPR interrupt workaround, registers syscore suspend/resume hooks, and clears OF populated state so a later power-domain driver can still bind. Allocation translates only SPI-style OF specs, sets child hwirq/chip data, and allocates parent IRQs with the parent fwnode.

## Dependencies
The file depends on OF address/IRQ parsing, hierarchical irqdomains, syscore ops, parent irqchip callbacks, and i.MX-specific GPC register layouts for i.MX7D and i.MX8MQ compatible data.

## Integration Points
`IRQCHIP_DECLARE()` entries bind `fsl,imx7d-gpc` and `fsl,imx8mq-gpc`. The child domain is installed as the default domain and wraps a parent interrupt domain. Suspend integration writes wakeup masks to the configured CPU wake registers and restores normal masks on resume.

## Risks
Only SPI interrupts should target this domain; PPIs are rejected. Wake masks use inverted semantics, so mistakes in set-wake handling can enable or block wake sources. The code stores a single global instance for syscore callbacks, so it assumes one active GPCv2 irqchip instance.

## Test/Build Signals
Build signals are i.MX OF irqchip and hierarchical irqdomain support. Runtime signals include successful parent-domain discovery, correct masking/unmasking through both GPC and parent chip, suspend wake behavior, and no unknown-compatible or register-map errors.
