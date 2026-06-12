# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_phylink.c

## Purpose

This file integrates the FBNIC MAC and PCS with Linux phylink. It maps firmware AUI/FEC settings to phylink interfaces, exposes ethtool pause/link/FEC helpers, creates and destroys the XPCS-backed phylink instance, and delays carrier reporting until PMD training completes.

## Important APIs/Data Structures

- `fbnic_phylink_create()` creates the XPCS PCS from the FBNIC MDIO bus, configures phylink capabilities and supported interfaces, loads firmware link settings, and creates `struct phylink`.
- `fbnic_phylink_destroy()` releases phylink and XPCS PCS resources.
- `fbnic_phylink_mac_ops` wires phylink callbacks to FBNIC MAC vtable operations.
- Etthool-facing wrappers include pause get/set, link ksettings get, and FEC parameter reporting.
- `fbnic_phylink_pmd_training_complete_notify()` transitions PMD state from training to send-data and notifies phylink PCS changes.

## Control Flow

Netdev allocation calls `fbnic_phylink_create()`. The create path builds a PCS using MDIO address zero, initializes `phylink_config`, sets supported 25G/50G/LAUI/100G interfaces, retrieves firmware AUI/FEC defaults, and creates phylink using the selected interface.

During phylink state changes, `mac_prepare` masks/clears PCS interrupts and lets MAC reset PMD state if needed. `mac_finish` retests link and re-enables link interrupts. `mac_link_down` calls MAC link-down and increments `link_down_events`. `mac_link_up` stores pause state, reconfigures RX drop mode, and calls MAC link-up.

The service task periodically calls `fbnic_phylink_pmd_training_complete_notify()`. After the training timer expires and atomic state transitions succeed, it calls `phylink_pcs_change()` to trigger a fresh link resolution.

## Dependencies

The file depends on kernel phylink, PHY, and `pcs-xpcs` APIs. It uses `fbnic.h`, `fbnic_mac.h`, and `fbnic_netdev.h` for device state, MAC vtable callbacks, AUI/FEC enums, and netdev-private phylink fields.

## Integration Points

- `fbnic_mdio.c` provides the MDIO bus consumed by `xpcs_create_pcs_mdiodev()`.
- `fbnic_mac.c` provides firmware link settings, PMD state, link polling, and link up/down programming.
- `fbnic_txrx.c` receives pause-state updates through `fbnic_config_drop_mode()`.
- `fbnic_netdev.c` exposes these helpers through ethtool operations and calls destroy during netdev free.

## Risks

- Interface selection depends on compact AUI enum semantics; wrong mapping can create phylink with the wrong PCS mode.
- PMD training completion uses `cmpxchg()` and jiffies checks to avoid races with link flaps. Incorrect ordering can cause missed carrier changes.
- FEC reporting treats PAM4 modes as auto-capable while active FEC follows cached firmware/driver state; mismatch with hardware would confuse ethtool users.
- `mac_config` is empty, so all meaningful configuration is assumed to be handled by firmware, XPCS, and MAC callbacks.

## Test/Build Signals

- Build should validate current phylink MAC op signatures and XPCS helper availability.
- Runtime tests should cover phylink creation, ethtool link mode display, pause get/set, FEC reporting for RS/Base-R/off modes, and link up after the PMD training delay.
- Link flap testing should confirm logs are not spammed during the 4-second training window and that `link_down_events` increments on real down events.
