# Research: sources/linux/arch/powerpc/sysdev/cpm2_pic.c

## Purpose
Implements the CPM2 internal interrupt controller as a Linux IRQ domain/chip, handling mask/unmask/ack, trigger-type programming, and interrupt-number translation.

## Important APIs/Data Structures
The core state is `cpm2_intctl`, `cpm2_pic_host`, and `ppc_cached_irq_mask[2]`. Static lookup tables `irq_to_siureg` and `irq_to_siubit` translate hardware IRQ numbers to mask/pending register positions. Exported interfaces are `cpm2_get_irq()` and `cpm2_pic_init()`. The IRQ chip is `cpm2_pic`.

## Control Flow
`cpm2_pic_init()` maps the controller from `cpm2_immr`, masks and acks all sources, resets priority defaults, creates a linear IRQ domain, and installs it as the default host. Normal interrupt flow uses `cpm2_get_irq()` to read `SIVEC`, translate zero to “no interrupt,” and map the hardware IRQ through the domain. Per-IRQ operations manipulate cached masks and hardware registers, while `cpm2_set_irq_type()` validates allowed trigger modes, updates Linux handler selection, and programs the external/Port-C sense register where applicable.

## Dependencies
Depends on CPM2 IMMR/register definitions, Linux IRQ/irqdomain APIs, and the local header for external declarations.

## Integration Points
Forms the interrupt backend for CPM2-based platforms and is called by platform interrupt setup code through `cpm2_pic_init()`. `cpm2_get_irq()` is used by the architecture’s interrupt dispatch path.

## Risks
The mapping from IRQ number to bit position is non-linear and table-driven; any table damage breaks interrupt routing globally. Trigger programming supports only a subset of Linux senses depending on source class, so callers requesting unsupported types receive errors. The code uses cached masks without extra locking, assuming controller access happens in the expected interrupt-core context.

## Test/Build Signals
Build signals are successful linkage with CPM2 support. Runtime validation includes correct default-domain creation, expected interrupt delivery via `cpm2_get_irq()`, and proper masking/trigger behavior. Spurious-IRQ behavior is partially mitigated by the explicit memory barrier in `cpm2_end_irq()`.
