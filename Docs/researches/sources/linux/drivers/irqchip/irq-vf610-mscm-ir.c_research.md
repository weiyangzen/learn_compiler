# Research: sources/linux/drivers/irqchip/irq-vf610-mscm-ir.c

## Purpose
This file implements the Freescale/NXP VF610 MSCM interrupt router. It routes peripheral interrupts to the currently running CPU and wraps a parent GIC or NVIC domain.

## Important APIs/Data Structures
`struct vf610_mscm_ir_chip_data` stores the MSCM IR base, current CPU routing mask, saved routing registers, and whether the parent is NVIC. `vf610_mscm_ir_irq_chip` forwards parent operations while overriding enable/disable to program route registers. `mscm_irq_domain_ops` provides hierarchical translate/allocation.

## Control Flow
Init finds the parent domain, maps MSCM registers, reads the CPU number from a syscon `fsl,cpucfg`, computes the CPU mask, creates a 112-line hierarchical domain, detects NVIC parents, and registers a CPU PM notifier. Allocation installs the local chip for each hwirq and builds either a one-cell NVIC parent fwspec or a three-cell GIC SPI fwspec. Enable writes the CPU mask into `MSCM_IRSPRC(hwirq)` before enabling the parent; disable clears it.

## Dependencies
The driver depends on OF, syscon/regmap, CPU PM notifications, parent irqdomains, GIC binding constants, and MSCM MMIO registers.

## Integration Points
Compatible string is `fsl,vf610-mscm-ir`. Downstream interrupts use two-cell specifiers. Parent compatibility with `arm,armv7m-nvic` changes parent fwspec construction.

## Risks
The driver is singleton via global `mscm_ir_data`. CPU route register state must be saved/restored around cluster PM transitions. `WARN_ON` detects route bits outside the current CPU mask. Incorrect `fsl,cpucfg` phandle breaks routing.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation should cover GIC and NVIC parents, enable/disable route programming, CPU PM save/restore, and all 112 route registers.
