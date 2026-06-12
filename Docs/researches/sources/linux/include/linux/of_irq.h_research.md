# Research: sources/linux/include/linux/of_irq.h

## Purpose
Declares Device Tree interrupt parsing, mapping, and IRQ domain discovery helpers.

## Important APIs/data structures
`struct of_irq` stores controller node, interrupt specifier cells, and size. APIs include `of_irq_parse_one`, `of_irq_parse_raw`, `of_irq_find_parent`, `of_irq_count`, `of_irq_to_resource`, `of_irq_to_resource_table`, `irq_of_parse_and_map`, and `of_irq_get` variants.

## Control flow
Callers parse an interrupt index from a device node, walk interrupt-parent relationships, translate specifiers through the interrupt domain, map them to Linux IRQ numbers or resources, and release node references as needed.

## Dependencies
Depends on core OF, IRQ domains, resources, endian cells, and interrupt-controller bindings.

## Integration points
Integrates DT interrupt specifiers with Linux IRQ allocation, platform resources, and driver probe paths.

## Risks
Incorrect `#interrupt-cells`, missing interrupt parents, or domain absence yields invalid IRQs. Drivers must distinguish zero/negative error returns from valid mapped IRQ numbers.

## Test/build signals
Build signals include IRQ users compiling under OF and non-OF configs. Runtime signals include nonzero mapped IRQs, correct trigger flags in resources, and interrupt delivery from DT-described controllers.
