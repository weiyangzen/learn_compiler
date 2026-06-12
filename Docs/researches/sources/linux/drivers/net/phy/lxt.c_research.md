# Research: sources/linux/drivers/net/phy/lxt.c

## Purpose
`lxt.c` supports legacy Intel/Level One LXT970, LXT971, and LXT973 PHYs. It provides interrupt handling for LXT970/LXT971, LXT970 configuration reset, an LXT973-A2 read erratum workaround, and LXT973 fiber-mode detection.

## Important APIs and Data Structures
- `lxt97x_driver[]` contains four entries: LXT970, LXT971, LXT973-A2 exact match, and broader LXT973 match.
- LXT970 uses `MII_LXT970_IER`, `MII_LXT970_ISR`, and `MII_LXT970_CONFIG`.
- LXT971 uses `MII_LXT971_IER` and `MII_LXT971_ISR`.
- LXT973 uses `MII_LXT973_PCR` with `PCR_FIBER_SELECT` to decide whether the PHY is in fiber mode.
- LXT973 fiber state is stored by assigning a non-NULL sentinel to `phydev->priv`.

## Control Flow
- LXT970 interrupt acknowledgment reads `MII_BMSR` followed by `MII_LXT970_ISR`, matching its clear-on-read sequence. Its handler repeats this sequence and triggers phylib if `MII_LXT970_IRS_MINT` is set.
- LXT971 interrupt acknowledgment reads its ISR. Its handler triggers when any masked event bit in `MII_LXT971_ISR_MASK` is set.
- LXT970 config initialization writes zero to its configuration register.
- `lxt973a2_update_link()` works around an erratum where odd register reads can return the previous even register by doing a fake read and retrying link status reads if BMSR equals BMCR.
- `lxt973a2_read_status()` manually resolves speed, duplex, link partner advertising, and pause for autonegotiated links, with an extra retry if LPA equals local advertisement. Forced mode delegates to `genphy_read_status_fixed()`.
- `lxt973_probe()` detects fiber mode, forces 100/full with autoneg disabled, marks `phydev->port = PORT_FIBRE`, and makes `lxt973_config_aneg()` a no-op.

## Dependencies
- Phylib generic suspend/resume, fixed-status reads, pause resolution, and state machine trigger APIs.
- MII helper functions such as `mii_lpa_to_linkmode_lpa_t()`.
- Standard PHY registers and legacy vendor-specific register definitions.

## Integration Points
- Interrupt-capable LXT970/LXT971 integrate with phylib IRQ handling.
- LXT973 fiber selection integrates with MAC/ethtool by setting `PORT_FIBRE` and forcing the expected 100/full non-autoneg mode.
- The A2 erratum path replaces generic status reading for the exact-match A2 entry.

## Risks
- The LXT973 fiber-mode sentinel uses a function pointer value in `phydev->priv`, which is unconventional and must not be mistaken for allocated private data.
- The A2 erratum workaround relies on retry heuristics comparing unrelated registers; simplifying it could reintroduce false reads.
- LXT970 interrupt clear order matters because BMSR must be read before the vendor ISR.
- LXT973 fiber mode bypasses autonegotiation entirely; user-requested aneg changes are intentionally ignored.

## Test and Build Signals
- Build should compile all legacy driver entries and MDIO IDs.
- Runtime tests should cover LXT970/LXT971 interrupt enable/disable and handler paths, LXT973 copper versus fiber probe behavior, A2 status reads under autoneg and forced modes, and suspend/resume on supported entries.
