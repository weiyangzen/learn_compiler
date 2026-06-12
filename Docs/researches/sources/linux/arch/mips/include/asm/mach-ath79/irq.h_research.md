# Research: sources/linux/arch/mips/include/asm/mach-ath79/irq.h

## Purpose
This header defines the ATH79 interrupt number layout. It partitions Linux IRQ space into CPU IRQs, misc IRQs, PCI IRQs, and two small extra banks (`IP2`, `IP3`) and then includes the generic MIPS IRQ support layer.

## Important APIs/Data Structures
The important interface is the macro set: `ATH79_CPU_IRQ()`, `ATH79_MISC_IRQ()`, `ATH79_PCI_IRQ()`, `ATH79_IP2_IRQ()`, `ATH79_IP3_IRQ()`, their bases and counts, and `NR_IRQS`.

## Control Flow
Interrupt controller code uses these constants to translate hardware interrupt sources into Linux IRQ numbers. Device and platform code then refer to the computed Linux IRQ values rather than raw controller bit positions.

## Dependencies
The header depends on the MIPS generic IRQ layer via `<asm/mach-generic/irq.h>`. It also assumes the machine’s actual interrupt controller and status registers are handled elsewhere using a numbering scheme compatible with these ranges.

## Integration Points
It integrates directly with ATH79 interrupt dispatch, PCI interrupt routing, and any board code that needs fixed IRQ numbers for platform devices. The register-level side of the mapping is supplied by the reset/misc interrupt definitions in `ar71xx_regs.h`.

## Risks
The file is short, but numbering mistakes here would cascade into hard-to-debug device failures because handlers would bind to the wrong Linux IRQ. `NR_IRQS` is also a hard ceiling; new interrupt banks would require coordinated expansion.

## Test/Build Signals
Compile-time signals are minimal because these are pure constants. Runtime validation is successful registration and delivery of CPU, misc, PCI, and IP2/IP3 interrupts without collisions or off-by-one numbering errors.
