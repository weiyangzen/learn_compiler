# Research: sources/linux/arch/powerpc/platforms/512x/mpc5121_ads_cpld.c

## Purpose
This file implements the MPC5121 ADS CPLD-backed cascaded interrupt controller. It maps CPLD status and mask registers, exposes a 16-line irq domain, and forwards pending child interrupts from a parent cascade IRQ.

## Important APIs/Data Structures
`struct cpld_pic` mirrors the CPLD register layout. Global state includes `cpld_regs`, `cpld_pic_node`, and `cpld_pic_host`. `cpld_pic` is the `irq_chip`, and `cpld_pic_host_ops` defines the irq-domain mapping callbacks.

## Control Flow
`mpc5121_ads_cpld_map()` locates the DT node and maps the register block. `mpc5121_ads_cpld_pic_init()` parses the cascade IRQ, programs default routing and masks, creates a linear irq domain, and installs `cpld_pic_cascade()` as the chained handler. The cascade handler checks PCI status first, then misc status, and dispatches the first unmasked pending line through `generic_handle_domain_irq()`.

## Dependencies
Depends on OF node lookup, OF IRQ parsing, irq-domain APIs, byte I/O helpers, and the ADS header.

## Integration Points
`mpc5121_ads.c` calls `mpc5121_ads_cpld_map()` during arch setup and `mpc5121_ads_cpld_pic_init()` during IRQ init. Child drivers rely on the resulting irq domain.

## Risks
The controller only handles the first pending CPLD source per entry and hardcodes ignored bits and routing assumptions. Missing DT nodes or failed mappings degrade interrupt support silently after error logs.

## Test/Build Signals
Build signals are successful use of irq-domain interfaces and ADS symbols. Runtime indicators include CPLD PIC init errors, successful cascade IRQ mapping, and correct delivery of PCI and misc child interrupts.
