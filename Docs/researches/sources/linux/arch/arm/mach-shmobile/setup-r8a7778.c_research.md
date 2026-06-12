# Research: sources/linux/arch/arm/mach-shmobile/setup-r8a7778.c

## Purpose
This file registers the R8A7778 DT machine descriptor and programs the interrupt-routing hardware so external interrupts are delivered to ARM. It is a compact SoC-specific setup layer around generic irqchip initialization.

## Important APIs/Data Structures
The important routine is `r8a7778_init_irq_dt()`, which maps the HPB register block and writes `INT2NTSR*` and `INT2SMSKCR*`. The descriptor `DT_MACHINE_START(R8A7778_DT, ...)` binds this IRQ init with the shared delay and late-init helpers.

## Control Flow
During boot, the descriptor-selected IRQ init maps the HPB block, calls `irqchip_init()`, routes all interrupts to ARM, unmasks the known INTCS2 lines, and unmaps the register space. The rest of the machine setup then uses the shared Renesas helpers.

## Dependencies
It depends on the fixed HPB register layout and the generic IRQ chip infrastructure. The direct `BUG_ON(!base)` means mapping failure is treated as fatal.

## Integration Points
This file is the R8A7778-specific partner of common Renesas support like `timer.c` and `suspend.c`. It owns the interrupt-side hardware setup that generic code cannot infer from DT alone.

## Risks
Programming the wrong routing or unmask values can make interrupts disappear or flood immediately. The hard-coded masks also need maintenance if later SoC documentation revises which INTCS2 lines should be exposed.

## Test/Build Signals
Build success is straightforward. Runtime validation is correct interrupt delivery to ARM and stable boot without unexpected masked or storming IRQ sources.
