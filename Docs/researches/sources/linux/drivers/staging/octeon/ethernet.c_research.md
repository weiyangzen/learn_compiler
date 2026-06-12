# Research: sources/linux/drivers/staging/octeon/ethernet.c

## Purpose
Owns the Octeon Ethernet platform driver, module parameters, hardware pool setup, netdev creation, common netdev operations, periodic link/stat polling, and teardown.

## Important APIs/Data Structures
Global parameters configure packet-buffer count, POW receive/send groups, POW send list, and NAPI weight. `cvm_oct_device[]` indexes netdevs by IPD port. `struct octeon_ethernet` private state is initialized here. Multiple `net_device_ops` tables select NPI, XAUI, SGMII, SPI, RGMII, and POW behavior.

## Control Flow
Probe configures FPA pools, initializes packet I/O, sets POW receive group tagging, enables input, initializes FAU counters, optionally registers a `pow%d` virtual netdev, enumerates helper interfaces/ports, allocates netdevs, assigns ops by interface mode, handles fixed links, registers devices, schedules periodic work, initializes TX/RX subsystems, and starts RX refill work. Common init sets MAC, offload flags, ethtool ops, filters, MTU, and clears stats. Open enables GMX and link handling through common or interface-specific wrappers. Remove disables IPD/PKO, stops workers, shuts down RX/TX, unregisters netdevs, frees pools, and clears device slots.

## Dependencies
Depends on platform/OF, netdev core, PHY/fixed-link APIs, Octeon CVMX helpers/CSRs, memory/RX/TX/MDIO helper files, and VLAN configuration.

## Integration Points
Binds to `cavium,octeon-3860-pip`. Exposes physical ports as `eth%d`, `spi%d`, `xaui%d`, etc., and optionally `pow%d`. Device-tree child nodes provide port properties and PHY links.

## Risks
Probe continues past some per-port registration failures. Several failure paths after global hardware initialization do not unwind earlier allocations until remove. MTU/filter programming is interface-mode dependent. Module parameters can route TX through POW instead of hardware, changing expected packet flow.

## Test/Build Signals
Boot should register netdevs for supported interfaces, populate FPA pools, initialize RX/TX IRQs, show carrier polling, allow MTU/MAC/filter changes, and remove cleanly without FPA leak warnings.
