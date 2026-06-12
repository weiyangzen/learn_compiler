# Research: sources/linux/drivers/soundwire/irq.c

## Purpose
`irq.c` implements optional SoundWire IRQ-domain support. It creates a linear IRQ domain for slave devices, maps slave indexes to Linux virtual IRQs, assigns the bus IRQ chip, and arranges devm cleanup of per-slave IRQ mappings.

## Important APIs and Data Structures
- `sdw_irq_create()` creates `bus->domain` and names `bus->irq_chip`.
- `sdw_irq_delete()` removes the IRQ domain.
- `sdw_irq_create_mapping()` maps a slave's index to `slave->irq` and registers a cleanup action.
- `sdw_irq_map()` is the irq-domain map callback that binds a virq to `bus->irq_chip`.
- `struct sdw_bus`, `struct sdw_slave`, `struct irq_domain`, and `struct irq_chip` are the key data structures.

## Control Flow
When a bus wants IRQ-domain support, it calls `sdw_irq_create()` with a firmware node. The function creates a linear domain sized for `SDW_FW_MAX_DEVICES` and stores the bus as host data. Mapping a slave calls `irq_create_mapping()` with the slave index; the map callback sets chip data to the bus, assigns the chip, marks the IRQ as nested threaded, and prevents probing. A devm action later disposes the mapping when the slave device is released.

## Dependencies
The implementation is compiled when `CONFIG_IRQ_DOMAIN` is enabled through declarations in `irq.h`. It depends on Linux IRQ domain, fwnode, and IRQ APIs plus SoundWire bus/slave structures.

## Integration Points
- Included from SoundWire bus paths that create bus-level IRQ domains and slave IRQ mappings.
- Slave drivers can use the resulting `slave->irq` as a normal nested threaded interrupt.
- The bus implementation must provide an initialized `bus->irq_chip` suitable for the domain.

## Risks
- `sdw_irq_delete()` assumes `bus->domain` is valid; callers should only delete after successful create.
- `sdw_irq_create_mapping()` warns on mapping failure but still registers the devm cleanup action, so a zero IRQ mapping reaches `irq_dispose_mapping(0)`.
- Domain size is fixed by `SDW_FW_MAX_DEVICES`; indexes outside that range cannot be mapped.
- The IRQ chip callbacks are not defined in this file, so bad bus-level chip setup fails at runtime.

## Test and Build Signals
With `CONFIG_IRQ_DOMAIN=y`, successful bus initialization should create a domain and slave addition should populate `slave->irq`. With the option disabled, `irq.h` stubs should compile out these operations. Runtime testing should verify nested-threaded behavior, devm cleanup on slave removal, and error handling when `irq_domain_create_linear()` fails.
