# Research: sources/linux/drivers/irqchip/irq-ls-extirq.c

## Purpose
This driver supports NXP Layerscape external IRQ polarity conversion. It sits as a hierarchical domain above a parent interrupt controller and uses SCFG INTPCR bits to invert low/falling inputs into parent-supported high/rising interrupts.

## Important APIs/Data Structures
`struct ls_extirq_data` holds the INTPCR MMIO pointer, lock, endianness flag, SoC variant flag, discovered IRQ count, and per-hwirq parent `irq_fwspec` mappings. `ls_extirq_chip` delegates most operations to the parent and implements `ls_extirq_set_type()`.

## Control Flow
`ls_extirq_probe()` finds the IRQ parent domain, allocates state, maps the INTPCR register, parses the node's `interrupt-map`, detects big-endian access and LS1021A/LS1043A bit ordering, then creates a hierarchy. Allocation validates the twocell child spec, assigns `ls_extirq_chip`, and allocates the parent IRQ from the pre-parsed map. Type setting calculates the appropriate INTPCR bit, writes it with a locked read-modify-write, rewrites low/falling requests to high/rising parent types, and forwards the parent type request.

## Dependencies
It uses OF platform probing, OF `interrupt-map` parsing, parent irqdomains, GIC binding constants, MMIO accessors with endian variants, and hierarchical IRQ helpers.

## Integration Points
The builtin platform driver matches `"fsl,ls1021a-extirq"`, `"fsl,ls1043a-extirq"`, and `"fsl,ls1088a-extirq"`. Child interrupts are described with twocell specs, while parent routing is driven by the DT interrupt map.

## Risks
Malformed `interrupt-map` data causes probe failure. Bit numbering differs for older SoCs, making compatible accuracy important. The controller only supports high/low level and rising/falling edge; other trigger types fail.

## Test/Build Signals
Signals include successful parent domain discovery, interrupt-map parsing, correct endian register updates, low/falling inversion behavior, and parent type calls receiving GIC-compatible high/rising requests.
