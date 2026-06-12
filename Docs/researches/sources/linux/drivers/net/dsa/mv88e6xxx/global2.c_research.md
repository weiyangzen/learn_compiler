# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global2.c

## Purpose
`global2.c` implements Global2 register helpers for interrupt routing, management frame handling, device/trunk/PVT tables, ingress rate initialization, switch MAC, ATU statistics, priority override, EEPROM access, indirect SMI PHY access, watchdog recovery, and nested Global2 IRQ domains.

## Important APIs/data structures
Public APIs include `mv88e6xxx_g2_read()`, `mv88e6xxx_g2_write()`, `mv88e6xxx_g2_wait_bit()`, management reserved-to-CPU helpers, device/trunk/PVT writes, switch MAC programming, ATU stats get/set, EEPROM get/set for 8-bit and 16-bit layouts, SMI PHY Clause 22/45 accessors, watchdog ops objects, IRQ setup/free, MDIO IRQ setup, and `mv88e6xxx_g2_misc_4_bit_port()`.

## Control flow
Most table operations build an UPDATE or BUSY command word, write data if needed, then poll the relevant BUSY bit. EEPROM reads/writes wait for BUSY and RUNNING clear, then use either command-embedded 8-bit data/address or separate 16-bit data registers. SMI PHY access writes address/data as needed and executes Clause 22 or Clause 45 command sequences. Global2 IRQ setup masks all sources, creates a 16-entry IRQ domain, maps the Global1 DEVICE interrupt to a threaded handler, and installs watchdog handling as a nested interrupt. The Global2 handler reads and clears the interrupt source register, then dispatches nested IRQs.

## Dependencies
The file depends on `global2.h`, `global1.h` for the parent Global1 DEVICE IRQ bit, `chip->info->global2_addr`, chip ops for reset/watchdog behavior, Linux IRQ domain APIs, MDIO/MII types, ethtool EEPROM structures, and base mv88e6xxx register access helpers.

## Integration points
It is used by devlink for PVT snapshots and ATU occupancy, by PHY/MDIO buses for indirect SMI access, by EEPROM ethtool callbacks, by setup code for trunks/device maps/priority override/management routing, and by interrupt setup for PHY/serdes/watchdog nesting.

## Risks
Indirect hardware command sequences require strict wait ordering; skipping waits can corrupt reads/writes. EEPROM 16-bit odd-byte handling is endian-sensitive and preserves adjacent bytes through read-modify-write. `mv88e6xxx_g2_watchdog_setup()` does not dispose the IRQ mapping if `request_threaded_irq()` fails. Watchdog actions can trigger chip reset inside interrupt context under register lock, so reset ops must be safe there.

## Test/build signals
Build signals include IRQ domain, MDIO, and ethtool EEPROM symbols resolving. Runtime signals include nested Global2 interrupts firing, PHY IRQs assigned to MDIO bus slots, EEPROM reads/writes reporting correct byte counts, ATU devlink occupancy returning nonzero values on populated tables, trunk/device/PVT programming behaving in multi-chip or LAG setups, and watchdog logs/reset behavior on forced events.
