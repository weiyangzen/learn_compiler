# Research: sources/linux/drivers/soundwire/irq.h

## Purpose
`irq.h` is the local SoundWire IRQ-domain interface. It exposes IRQ-domain creation, deletion, and slave IRQ mapping when IRQ domains are enabled, and provides no-op stubs otherwise.

## Important APIs and Data Structures
- `sdw_irq_create(struct sdw_bus *bus, struct fwnode_handle *fwnode)` creates a bus IRQ domain.
- `sdw_irq_delete(struct sdw_bus *bus)` removes it.
- `sdw_irq_create_mapping(struct sdw_slave *slave)` assigns a Linux IRQ to a SoundWire slave.
- The header references `struct sdw_bus`, `struct sdw_slave`, and `struct fwnode_handle`.

## Control Flow
Callers can unconditionally include and call these functions. If `CONFIG_IRQ_DOMAIN` is enabled, the real implementations in `irq.c` are used. Otherwise, creation returns success and delete/mapping do nothing, letting buses and slave registration compile on configurations without IRQ-domain support.

## Dependencies
The header includes SoundWire core types and fwnode declarations. Its behavior is controlled by `IS_ENABLED(CONFIG_IRQ_DOMAIN)`.

## Integration Points
- Used by bus/slave code that wants firmware-described SoundWire interrupt lines without scattering preprocessor checks.
- The real implementation in `irq.c` supplies the functionality.
- Slave drivers observe the resulting IRQ only when mapping is active.

## Risks
- The no-op create stub returns success, so callers must not assume `bus->domain` is non-NULL unless IRQ-domain support is enabled.
- Code paths that require slave IRQs need separate capability checks; this header only removes build-time dependency.

## Test and Build Signals
Build both with and without `CONFIG_IRQ_DOMAIN` to validate real and stub paths. Runtime signal with IRQ domains enabled is nonzero `slave->irq` after mapping. Runtime signal with IRQ domains disabled is that bus and slave registration proceed without IRQ mappings.
