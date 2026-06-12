# Research: sources/linux/arch/m68k/mac/macints.c

## Purpose
This file is the Macintosh-specific top-level IRQ controller glue for m68k. It defines the generic Mac IRQ chip and dispatches enable/disable/startup/shutdown requests to VIA, OSS, PSC, or Baboon backends depending on the machine’s hardware topology.

## Important APIs/Data Structures
The central data structure is `static struct irq_chip mac_irq_chip`, which names the controller and supplies `mac_irq_enable`, `mac_irq_disable`, `mac_irq_startup`, and `mac_irq_shutdown`. Public entry points are `mac_init_IRQ()`, `mac_irq_enable()`, and `mac_irq_disable()`. `mac_nmi_handler()` handles autovector level 7 non-maskable interrupts.

## Control Flow
`mac_init_IRQ()` first registers the Mac IRQ domain with `m68k_setup_irq_controller()`, then chooses which chained top-level handlers to install: OSS-based machines call `oss_register_interrupts()`, others use `via_register_interrupts()`, and optional PSC, Baboon, and IOP handlers are added if their presence flags or bases are set. It finally requests the NMI handler on `IRQ_AUTO_7`. At runtime, `mac_irq_enable()` and `mac_irq_disable()` decode the synthetic IRQ source field and fan out to `via_irq_*`, `oss_irq_*`, `psc_irq_*`, or `baboon_irq_*`. Startup and shutdown special-case NuBus source 7 on non-OSS systems so that `via_nubus_irq_startup()` and `via_nubus_irq_shutdown()` can manage the shared umbrella line correctly.

## Dependencies
Dependencies include the presence flags and APIs from `via.c`, `oss.c`, `psc.c`, `iop.c`, and `baboon.c`, the Mach IRQ numbering scheme from `<asm/macints.h>`, and generic m68k IRQ controller helpers.

## Integration Points
`config.c` installs `mac_init_IRQ` as `mach_init_IRQ`. All lower-level interrupt controller files are reached through this file, making it the central integration point for model-dependent IRQ topology. The NMI path also uses architecture register dump helpers.

## Risks
The correctness of the synthetic IRQ-source routing depends on the numbering layout staying aligned with comments and controller implementations. A wrong presence flag from early init can install the wrong chained handlers or send enable/disable requests to the wrong backend. NuBus and Baboon are especially delicate because they sit behind additional dispatch layers.

## Test/Build Signals
Build signal: successful setup of the `mac_irq_chip` and references to all controller backends. Runtime signals include clean IRQ registration at boot, working autovector dispatch, and correct NMI register dumps without recursion.
