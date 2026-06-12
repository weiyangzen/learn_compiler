# Research: sources/linux/drivers/of/irq.c

## Purpose
`irq.c` translates interrupt descriptions in Device Tree into Linux IRQ mappings. It parses `interrupts`, `interrupts-extended`, `interrupt-parent`, and `interrupt-map`, initializes interrupt controllers in parent-first order, and resolves MSI domains through `msi-map` or `msi-parent`.

## Important APIs/Data Structures
- IRQ parsing/mapping: `irq_of_parse_and_map()`, `of_irq_find_parent()`, `of_irq_parse_raw()`, `of_irq_parse_one()`, `of_irq_get()`, `of_irq_get_byname()`, `of_irq_count()`.
- Resource conversion: `of_irq_to_resource()`, `of_irq_to_resource_table()`.
- Interrupt-map iteration: `of_irq_parse_imap_parent()`, `of_imap_parser_init()`, `of_imap_parser_one()`.
- Controller init: `struct of_intc_desc`, `of_irq_init()`.
- MSI helpers: `of_msi_xlate()`, `of_msi_map_get_device_domain()`, `of_msi_get_domain()`, `of_msi_configure()`.

## Control Flow
`of_irq_parse_one()` first copies the device `reg` address into a bounded buffer, then prefers `interrupts-extended`. If unavailable, it finds the interrupt parent, reads parent `#interrupt-cells`, and extracts the indexed tuple from `interrupts`. It then calls `of_irq_parse_raw()`, which walks interrupt parents, applies `interrupt-map-mask`, matches child address/interrupt specifiers, resolves target parent phandles, and stops at an available interrupt controller unless the controller is on the compatibility denylist for generic map parsing.

`of_irq_get()` parses an interrupt, requires an existing irq domain, and creates the mapping. `of_irq_init()` collects matching available interrupt-controller nodes, records their parent relationship, then repeatedly initializes controllers whose parent has already been initialized, starting with root controllers that have no parent.

MSI translation walks up `struct device` parents looking for `msi-map` or `msi-parent`; `of_map_id()` handles range translation and target node lookup, while `of_msi_get_domain()` scans `msi-parent` phandles for a matching irq domain token.

## Dependencies
The file depends on OF core parsing and mapping helpers, irq domains, `irq_create_of_mapping()`, fwspec helpers, module exports, allocation/list APIs, and private `of_irq_parse_imap_parent()` declarations. Oldworld Mac and other OF IRQ workaround globals are referenced through public OF IRQ headers.

## Integration Points
Platform IRQ controller drivers call `of_irq_init()` with match tables. Device drivers use `platform_get_irq()` paths that eventually reach `of_irq_get()` or resource-table helpers. MSI-capable buses and devices use the MSI helpers to bind devices to irq domains.

## Risks
Interrupt-map parsing is malformed-DT sensitive: bad cell counts, missing `reg` when address cells are required, unavailable mapped parents, and missing parent domains all cause failure. Some legacy controllers intentionally bypass generic `interrupt-map` handling via `of_irq_imap_abusers`. Reference ownership is important because successful parse returns `out_irq->np` with a reference held. `of_irq_get_affinity()` does not drop `oirq.np` on all return paths in the visible code, so callers and maintainers should review lifetime expectations around fwspec population.

## Test/Build Signals
Runtime signals include debug traces under dynamic debug and errors when child controllers remain without initialized parents. Build coverage depends on irq domain and OF IRQ users. Integration tests are usually platform boot tests, interrupt-controller driver init, and device probe behavior that returns `-EPROBE_DEFER` until domains exist.
