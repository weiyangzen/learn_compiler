# Research: sources/linux/drivers/net/ethernet/ti/davinci_mdio.c

## Purpose

`davinci_mdio.c` implements the TI DaVinci/CPSW MDIO bus controller. It registers an `mii_bus`, supports normal hardware MDIO transactions and a manual bit-banged mode for selected K3 SoCs, manages runtime/system PM, scans or registers PHYs from DT, and provides Clause 22/45 access when in bitbang mode.

## Important APIs/Data Structures

- `struct davinci_mdio_regs` maps the MDIO controller register block, including control, alive/link state, user interrupt masks, manual interface, poll control, and per-user access/physel registers.
- `struct davinci_mdio_data` stores platform data, bitbang controller, MMIO pointer, clock, device, mii bus, runtime state, access timing, scan behavior, clock divider, and manual-mode flag.
- `davinci_mdio_read()`/`davinci_mdio_write()` implement hardware user-access transactions.
- `davinci_mdiobb_*()` wrap generic `mdiobb` Clause 22/45 operations with runtime PM.
- `davinci_mdio_common_reset()` enables the controller/manual mode, waits for bus scan settling, reports version/frequency, and sets `phy_mask` from the alive register unless DT child nodes should control registration.

## Control Flow

- Probe allocates driver data, determines manual mode from SoC family match, allocates either a bitbang or normal MDIO bus, parses DT or platform bus frequency, assigns bus callbacks, gets/maps resources and clock, computes clock divider/access timing, enables runtime PM, and registers the MDIO bus with `of_mdiobus_register()`.
- Hardware read/write validate PHY/register fields, resume runtime PM, wait for any prior access, issue `USERACCESS_GO`, wait for completion, return data on ACK or error, then autosuspend.
- `wait_for_user_access()` handles busy user-access state, detects an idled controller that may have been clobbered by EMAC reset, re-enables the controller, and asks the caller to retry with `-EAGAIN`.
- Runtime suspend disables the scan state machine and waits for idle in normal mode; runtime resume either enables manual mode or normal MDIO operation.
- System suspend records whether runtime was active, forces runtime suspend if necessary, and switches pinctrl to sleep; resume restores default pins and runtime state.

## Dependencies

- Linux MDIO/PHY, OF MDIO, mdiobb, platform, clock, runtime PM, pinctrl PM, iopoll, and SoC matching APIs.
- Platform data type from `linux/davinci_emac.h`.
- DT properties include `bus_freq`, optional child PHY nodes, and compatible strings `ti,davinci_mdio`/`ti,cpsw-mdio`.

## Integration Points

- DaVinci EMAC and CPSW-style Ethernet drivers rely on this bus for PHY discovery and management.
- Manual mode is enabled for AM62X, AM64X, AM65X, J7200, J721E, and J721S2 SoC families in this file.
- `of_mdiobus_register()` connects DT PHY child nodes or falls back to scanning depending on whether child nodes are present.

## Risks

- `davinci_mdio_read()` visibly calls `wait_for_user_access(data)` twice before issuing the read in this snapshot, which may be unintended latency or a duplicated line.
- DT probe requires `bus_freq`; missing property is fatal even though a default exists for non-DT platform data.
- Manual-mode selection by SoC family is broad; mismatched firmware/DT/hardware behavior could select bitbang mode incorrectly.
- Runtime PM wraps each transaction; autosuspend timing and controller reset interactions are important under heavy PHY polling.

## Test/Build Signals

- Build coverage should include normal MDIO, manual bitbang mode, OF, runtime PM, and suspend/resume configurations.
- Runtime signals include MDIO bus registration, PHY detection/logging, successful Clause 22/45 reads/writes, correct `phy_mask` behavior with and without DT child PHY nodes, and no user-access timeouts during EMAC resets.
- PM tests should verify autosuspend/resume around repeated PHY operations and pinctrl sleep/default transitions.
