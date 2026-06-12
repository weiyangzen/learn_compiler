# Research: sources/linux/drivers/net/dsa/mv88e6xxx/pcs-639x.c

## Purpose
`pcs-639x.c` implements Clause 45 SERDES PCS support for 88E6390/6393x families, covering SGMII/1000BASE-X/2500BASE-X and XG modes such as 5GBASE-R, 10GBASE-R, XAUI/RXAUI, and USXGMII. It also applies required SERDES errata workarounds.

## Important APIs/data structures
The key structure is `struct mv88e639x_pcs`, embedding an MDIO device, separate `sgmii_pcs` and `xg_pcs`, erratum/support flags, current interface, IRQ state, name, and dynamic IRQ handler pointer. Exported ops are `mv88e6390_pcs_ops` and `mv88e6393x_pcs_ops`. Internal helpers wrap Clause 45 read/write/modify, PCS allocation, IRQ setup, SGMII ops, XG ops, and errata sequences.

## Control flow
Initialization maps a SERDES lane, allocates one PCS object, assigns SGMII and XG phylink ops, applies family-specific flags or errata, sets IRQ/poll mode, and stores the object as port PCS private data. `pcs_select()` returns the SGMII PCS for SGMII/1000BASE-X/2500BASE-X and XG PCS for high-speed modes, rejecting 5G if unsupported. Enable callbacks set the active IRQ handler and unmask link-change sources. Pre/post config powers lanes down/up around mode changes and applies errata. SGMII state reads C22-like registers over C45 and decodes with `mv88e6xxx_pcs_decode_state()`. XG state reads STAT1 or USXGMII status and decodes speed/duplex.

## Dependencies
The file depends on Linux phylink, MDIO Clause 45 helpers, MII constants, `phy.h`, `port.h`, `serdes.h`, `global2.h`, and SERDES register constants from included mv88e6xxx headers. It uses `mv88e6xxx_default_mdio_bus()` and `mv88e6xxx_serdes_get_lane()`.

## Integration points
Chip operation tables use the exported PCS ops. Phylink uses selected `sgmii_pcs` or `xg_pcs` callbacks. SERDES IRQs are shared through one threaded handler that dispatches to the currently enabled PCS mode via `mpcs->handle_irq`.

## Risks
The shared `handle_irq` pointer means only the currently enabled PCS path handles IRQs; mode transitions must mask and update it correctly. Errata sequences write magic vendor registers across lanes or MMDs and are family/mode-specific. Power sequencing around CMODE changes is required on 6393x. `mv88e6390_pcs_init()` jumps to `err_free` after requesting an IRQ without freeing it if the checker enable step fails, so init failure after IRQ setup can leak the IRQ.

## Test/build signals
Runtime signals include PCS selection matching requested interface, SGMII and XG link changes through IRQ or polling, successful 2500BASE-X AN workaround, USXGMII status decode, 10G/5G speed reporting, and no SERDES CRC/link issues after reset on errata-affected chips.
