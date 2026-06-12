# Research: sources/linux/arch/arm/mach-imx/cpuidle-imx6q.c

## Purpose
- This file implements low-level power-management or system-control logic for Freescale/NXP i.MX platforms.
- It coordinates the hardware blocks that gate clocks, memory, interrupts, reset, or CPU power states during idle, suspend, restart, or hotplug sequences.

## Important APIs/Data Structures
- Key functions include `imx6q_enter_wait`, `imx6q_cpuidle_fec_irqs_used`, `imx6q_cpuidle_fec_irqs_unused`, `imx6q_cpuidle_init`.
- Important local data definitions include `cpuidle_device`, `cpuidle_driver`.
- Symbols exported to other machine code include `imx6q_cpuidle_fec_irqs_used`, `imx6q_cpuidle_fec_irqs_unused`.

## Control Flow
- The runtime path is organized around helpers such as `imx6q_enter_wait`, `imx6q_cpuidle_fec_irqs_used`, and `imx6q_cpuidle_fec_irqs_unused`, which sequence register setup and then hand off to generic kernel infrastructure.
- Static registration hooks include `EXPORT_SYMBOL_GPL(imx6q_cpuidle_fec_irqs_used)`, `EXPORT_SYMBOL_GPL(imx6q_cpuidle_fec_irqs_unused)`, which place the code on early-boot, arch-init, or subsystem-init execution paths.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/context_tracking.h>, <linux/cpuidle.h>, <linux/module.h>, <asm/cpuidle.h>, <soc/imx/cpuidle.h>, "common.h", "cpuidle.h", "hardware.h".
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- Other machine files integrate with it through exported helpers like `imx6q_cpuidle_fec_irqs_used`, `imx6q_cpuidle_fec_irqs_unused`.
- Kernel initcall registration is another explicit integration point because it controls when the file's setup runs relative to the rest of the platform.

## Risks
- This path touches CPU power, suspend, or secondary-core control; mistakes can manifest as hangs, lost wakeups, or CPUs that never come back online.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
