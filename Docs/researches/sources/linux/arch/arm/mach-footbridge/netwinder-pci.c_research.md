# Research: sources/linux/arch/arm/mach-footbridge/netwinder-pci.c

## Purpose
- This file implements Footbridge-era board support around ISA, RTC, PIT, PCI, or NetWinder-specific peripheral glue.
- It bridges legacy board wiring into generic Linux platform, PCI, clockevent, and hardware-management frameworks.

## Important APIs/Data Structures
- Key functions include `netwinder_map_irq`, `netwinder_pci_init`.
- Important local data definitions include `pci_dev`, `hw_pci`.

## Control Flow
- The runtime flow centers on `netwinder_map_irq` and the registration or callback sites that invoke it from the machine framework.
- Static registration hooks include `subsys_initcall(netwinder_pci_init)`, which place the code on early-boot, arch-init, or subsystem-init execution paths.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/kernel.h>, <linux/pci.h>, <linux/init.h>, <asm/irq.h>, <asm/mach/pci.h>, <asm/mach-types.h>.
- It is coupled to the rest of the `mach-footbridge` directory through local headers, exported symbols, and machine-specific Kconfig/Makefile selections.

## Integration Points
- Kernel initcall registration is another explicit integration point because it controls when the file's setup runs relative to the rest of the platform.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a ARM Footbridge/NetWinder machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
