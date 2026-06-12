# Research: sources/linux/drivers/net/ethernet/broadcom/genet/bcmgenet_wol.c

## Purpose

`bcmgenet_wol.c` implements Wake-on-LAN support for the Broadcom GENET driver. It exposes ethtool WOL get/set operations and programs the MAC/RBUF/HFB state needed to suspend into magic-packet or filter wake mode and later return to normal operation.

## Important APIs/data structures

- `bcmgenet_get_wol()` merges PHY WOL capabilities with MAC-supported `WAKE_MAGIC`, `WAKE_MAGICSECURE`, and `WAKE_FILTER`.
- `bcmgenet_set_wol()` delegates to PHY WOL first when possible, validates MAC-supported options, stores the secure password, and toggles device/IRQ wake capability.
- `bcmgenet_wol_power_down_cfg()` configures Magic Packet Detection, optional secure password registers, HFB ACPI mode, WOL clocking, CRC forwarding, RX enablement, and wake interrupts.
- `bcmgenet_wol_power_up_cfg()` disables the WOL clock, masks wake interrupts, disables MPD/ACPI/CRC-forward state, and restores PHY link-state tracking.
- `bcmgenet_poll_wol_status()` waits for `RBUF_STATUS_WOL` to confirm that the hardware entered WOL mode.
- `bcmgenet_set_mpd_password()` writes the six-byte secure-on password into UniMAC MPD password registers.

## Control flow

- EtHTool get first queries the PHY, then overlays MAC support only if the platform device is wake-capable. If the PHY owns a secure magic password, that password is preserved; otherwise the MAC-stored password is returned.
- EtHTool set first attempts PHY WOL. If PHY accepted an enabled WOL setting, the function returns that result. Otherwise it validates MAC wake capability and option bits, updates secure password storage, toggles `device_set_wakeup_enable()`, balances `enable_irq_wake()`/`disable_irq_wake()` for WOL IRQ and IRQ0, and stores `priv->wolopts`.
- Power-down only accepts `GENET_POWER_WOL_MAGIC`. It enables MPD and secure password matching when requested, sets HFB ACPI mode, polls for WOL-ready status, freezes PHY status updates by moving the PHY state to `PHY_READY`, enables the WOL clock, forces CRC forwarding and RX enablement, clears reset if needed, and unmasks MPD/HFB wake interrupts.
- Power-up disables the WOL clock and wake interrupt sources, disables MPD and ACPI mode if still active, clears CRC forwarding, and resumes PHY state as `PHY_RUNNING` or `PHY_NOLINK`.

## Dependencies

- `bcmgenet.h` supplies `struct bcmgenet_priv`, WOL power mode enum, register accessors, RBUF/HFB/UMAC interrupt bits, MPD bits, and CRC command bits.
- Linux PM and IRQ wake APIs control system wakeup behavior.
- PHYLIB WOL APIs are used so PHY-supported wake modes can coexist with MAC-supported modes.
- Clock framework controls the optional `enet-wol` clock.
- Netdevice and ethtool structures provide the public WOL API.

## Integration points

- `bcmgenet.c` installs `bcmgenet_get_wol()` and `bcmgenet_set_wol()` in ethtool ops.
- GENET system suspend calls `bcmgenet_wol_power_down_cfg()` through `bcmgenet_power_down()` during noirq suspend when wake is enabled.
- GENET resume calls `bcmgenet_wol_power_up_cfg()` through `bcmgenet_power_up()` before deciding whether the MAC remained active or requires full reset.
- HFB/RXNFC filters configured in the main driver can be left enabled as wake filters when `WAKE_FILTER` is selected.
- IRQ0 wake events and the optional WOL IRQ are coordinated with `priv->wol_irq_disabled` to avoid unbalanced IRQ wake calls.

## Risks

- `bcmgenet_wol_power_down_cfg()` assumes `dev->phydev` is valid and manipulates its state under the PHY lock; suspend ordering must ensure PHY attachment remains intact.
- WOL entry depends on `RBUF_STATUS_WOL` becoming set within roughly 50 ms. Failure path must undo MPD and ACPI enablement to avoid leaving partial wake state.
- CRC forwarding is intentionally enabled for WOL receive matching and must be cleared on resume or normal RX length handling can change.
- Secure magic password state is split between PHY and MAC. EtHTool get/set must avoid reporting the wrong password source.
- IRQ wake balancing relies on `priv->wol_irq_disabled`; any external change to IRQ wake state could cause imbalance.

## Test/build signals

- Build with `CONFIG_PM_SLEEP`, PHYLIB, ETHTOOL, and optional WOL IRQ resources.
- Runtime tests should cover ethtool `wol g`, `wol d`, `wol s sopass ...`, PHY-only WOL, MAC WOL, and unsupported option rejection.
- Suspend/resume tests should verify magic packet wake, secure magic wake, wake filter behavior, no-wake suspend, repeated WOL enable/disable without IRQ wake imbalance, and traffic recovery after resume.
- Failure injection around WOL status timeout and WOL clock enablement should confirm partial hardware state is unwound.
