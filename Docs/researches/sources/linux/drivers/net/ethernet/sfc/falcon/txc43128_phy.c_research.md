# Research: sources/linux/drivers/net/ethernet/sfc/falcon/txc43128_phy.c

## Purpose
Implements Falcon support for the Transwitch/Mysticom TXC-43128 CX4 retimer PHY, including MDIO reset/default programming, BIST, low-power and loopback reconfiguration, link polling, GPIO helpers, and PHY operation registration.

## Important APIs/data structures
- `struct txc43128_data` tracks the bug-10934 reset timer plus last PHY and loopback modes.
- `falcon_txc_set_gpio_val()` and `falcon_txc_set_gpio_dir()` manipulate PHYXS GPIO output and direction registers.
- `txc43128_phy_probe()`, `txc43128_phy_init()`, `txc43128_phy_reconfigure()`, `txc43128_phy_poll()`, `txc43128_phy_fini()`, and `txc43128_phy_remove()` implement the lifecycle.
- `txc_bist()` and `txc_bist_one()` run vendor BIST and validate all lane frame/error counters.
- `falcon_txc_phy_ops` exports the operation table to the Falcon driver.

## Control flow
Probe allocates private PHY data, declares required MMDs, enables Clause 45 plus Clause 22 emulation, and exposes supported loopback modes. Init resets PMA/PMD, verifies required MMDs, runs BIST, and applies hardware defaults.

Default application writes host-side amplitude/preemphasis settings, restores line-side analog defaults, configures LEDs, performs a logic reset, and lets board code initialize the PHY. Reconfiguration handles TX-disabled transitions with a full reset/default reapply/XAUI reset, applies transmit-disable and generic MDIO settings, changes low-power state across MMD/global/analog registers, and performs a logic reset only when mode or loopback state actually changed.

Polling reads link across required devices, reports fixed 10G full-duplex with wanted flow control, and works around bug 10934 by periodically logic-resetting while link remains down outside loopback. Offline tests reset the PHY, run BIST, reapply defaults, and report one `"bist"` result.

## Dependencies
- MDIO helpers from `mdio_10g.h` and driver internals from `efx.h`, `phy.h`, and `nic.h`.
- Board initialization via `falcon_board(efx)->type->init_phy()`.
- Falcon XAUI reset helper `falcon_reset_xaui()`.
- Kernel timing helpers `udelay()`, `jiffies`, and `time_after_eq()`.

## Integration points
- The Falcon board/NIC layer consumes `falcon_txc_phy_ops`.
- Self-test code invokes `.test_alive`, `.run_tests`, and `.test_name`.
- Ettool link settings are supplied through `mdio45_ethtool_ksettings_get()` and `ef4_mdio_set_link_ksettings`.
- Board-specific code can use exported GPIO helpers to control retimer pins.

## Risks
- BIST loops wait for the STOP bit to self-clear without an explicit timeout, so broken firmware/hardware could stall inside the polling loop.
- Reconfiguration intentionally avoids logic reset when nothing changed to prevent link glitches and IRQ storms; incorrect change detection can either miss required resets or create storms.
- Low-power handling touches several MMD register banks and must remain consistent with PHY mode transitions.
- Bug-10934 periodic resets while link is down may mask underlying signal issues but are required for recovery.

## Test/build signals
- Offline PHY BIST returns success/failure in result slot 0 named `"bist"`.
- Link polling changes `efx->link_state.up` and resets bug timer on link-up or loopback.
- Build checks depend on TXC-specific register constants, MDIO operations, and Falcon PHY operation signatures.
